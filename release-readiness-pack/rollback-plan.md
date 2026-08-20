# Operational Rollback Plan: Checkout API

> [!IMPORTANT]
> **Baseline Release Standard**: A deployment candidate is not ready for production without a documented, tested, and executable rollback procedure. This plan defines the precise steps required to restore production service to known-good version **v2.3** in the event of deployment failure or degraded runtime performance.

---

## 1. Executive Summary & Rollback Target

In accordance with `docs/architecture.md`, the target stable production version prior to candidate v2.4 is **v2.3** (Deployed 2026-06-01).

| Field | Production Target Baseline | Candidate Version |
| :--- | :--- | :--- |
| **Release Tag** | `v2.3` | `v2.4` |
| **Container Image** | `kalvium/checkout-api:v2.3` | `kalvium/checkout-api:v2.4` |
| **Kubernetes Namespace** | `checkout-system` | `checkout-system` |
| **Deployment Name** | `checkout-api` | `checkout-api` |
| **Status** | 🟢 **STABLE PRODUCTION BASELINE** | 🟡 Release Candidate |

---

## 2. Rollback Decision & Trigger Criteria

A rollback must be initiated immediately upon meeting any of the following operational conditions during or after the deployment window:

```mermaid
graph TD
    Deploy[Deploy Candidate v2.4] --> Monitor[Monitor Post-Deploy Telemetry]
    Monitor --> Check1{HTTP 5xx Rate > 1% or Latency > 500ms?}
    Monitor --> Check2{Pod CrashLoopBackOff or Unhealthy Status?}
    Monitor --> Check3{SQLite / Local Cache Warnings in Logs?}
    Check1 -->|Yes| TriggerRollback[TRIGGER ROLLBACK TO v2.3]
    Check2 -->|Yes| TriggerRollback
    Check3 -->|Yes| TriggerRollback
    Check1 -->|No| Healthy[Maintain Release v2.4]
```

### Automated Triggers
- **Error Spike**: HTTP `5xx` response error rate exceeds **1.0%** over a 3-minute rolling window.
- **Latency Degraded**: P95 latency exceeds **500ms** (baseline: <80ms).
- **Pod Failures**: Kubernetes pod restart count > 3 within 10 minutes or persistent `CrashLoopBackOff`.

### Operational Triggers
- **Configuration Fallback Detection**: Production application logs emit warnings regarding `warning_fallback_sqlite` or `warning_fallback_local`.
- **Database Connection Failure**: Failure to establish pooled PostgreSQL or Redis socket connections.

---

## 3. Step-by-Step Execution Procedure

### Phase A: Notification & Command Handover (T+0 min)
1. Announce rollback start in Slack channel `#checkout-api-release`.
2. Notify On-Call SRE Lead and Incident Commander.

### Phase B: Kubernetes Rollback Execution (T+1 min)

Execute standard Kubernetes rollout undo to revert to the previous Deployment revision:

```bash
# 1. Execute rollout undo against the checkout-system namespace
kubectl rollout undo deployment/checkout-api -n checkout-system

# 2. Alternatively, explicitly set the verified container image tag to v2.3
kubectl set image deployment/checkout-api checkout-api=kalvium/checkout-api:v2.3 -n checkout-system
```

### Phase C: Rollout Progress Tracking (T+2 min)

Monitor the status of the undo operation until all replicas are active:

```bash
# Track deployment rollout status
kubectl rollout status deployment/checkout-api -n checkout-system --timeout=120s
```

*Expected Terminal Output:*
```text
deployment "checkout-api" successfully rolled out
```

---

## 4. Post-Rollback Verification & Smoke Testing (T+5 min)

After triggering the rollback, execute the following verification steps to confirm that traffic is actively served by stable version **v2.3**:

### 1. Verify Active Image Tag in Deployment Manifest
```bash
kubectl get deployment checkout-api -n checkout-system -o jsonpath='{.spec.template.spec.containers[0].image}'
```
*Expected Output:* `kalvium/checkout-api:v2.3`

### 2. Verify Pod Health & Status
```bash
kubectl get pods -n checkout-system -l app=checkout-api -o wide
```
*Expected Output:* All pods in `Running` state with `READY 1/1`.

### 3. Application Endpoint Smoke Test
Execute an internal HTTP request against the service to verify payload version output:

```bash
kubectl exec -n checkout-system deploy/checkout-api -- curl -s http://localhost:5000/
```
*Expected Payload:*
```json
{
  "message": "Release Readiness Demo",
  "service": "checkout-api",
  "version": "v2.3"
}
```

```bash
kubectl exec -n checkout-system deploy/checkout-api -- curl -s http://localhost:5000/health
```
*Expected Payload:*
```json
{
  "checks": {
    "database": "connected",
    "redis": "connected"
  },
  "status": "healthy",
  "version": "v2.3"
}
```

---

## 5. Post-Mortem & Escalation Protocol

1. **Lock Candidate Branch**: Block further deployment attempts on `feature/readiness-pack` until remediations are applied.
2. **Log Artifact Capture**: Export pod logs and events prior to pod deletion:
   ```bash
   kubectl logs -n checkout-system -l app=checkout-api --previous > /tmp/v2.4-failure.log
   ```
3. **Post-Mortem Timeline**: Schedule incident post-mortem within 24 hours with SRE, DevOps, and Development Leads.
