# Operational Ownership & Governance

> [!IMPORTANT]
> **Governance Standard**: Every production release must have explicitly designated, accountable human owners across release engineering, operations, and development. Unowned or "orphaned" releases are strictly prohibited.

---

## 1. Release Metadata & Target Scope

| Property | Specification |
| :--- | :--- |
| **Service Name** | Checkout API (`checkout-api`) |
| **Candidate Version** | `v2.4` |
| **Target Cluster & Namespace** | Production Cluster (`checkout-system`) |
| **Target Deployment Manifest** | `k8s/deployment.yaml` |
| **Scheduled Release Window** | 2026-08-20 02:00 UTC - 04:00 UTC (Off-peak maintenance window) |
| **Active Post-Deploy Monitoring** | 120 minutes post-rollout |

---

## 2. Designated Operational Roles & Accountabilities

```mermaid
graph TD
    RO[Release Owner / SRE Lead] -->|Coordinates & Signs Off| Infra[Operational / Infra Lead]
    RO -->|Coordinates & Signs Off| Dev[Application / Dev Lead]
    RO -->|Directs On-Call| OnCall[On-Call Primary Responder]
    
    Infra -->|Executes| Rollout[K8s Manifest Application & Rollback]
    Dev -->|Remediates| Code[Application Code & Health Endpoints]
    OnCall -->|Monitors| Telemetry[Prometheus Metrics & Pod Logs]
```

### Role Matrix

| Operational Role | Primary Assigned Personnel | Secondary / Backup | Key Accountabilities |
| :--- | :--- | :--- | :--- |
| **Release Owner (SRE Lead)** | **Jane Doe** (`@jdoe-sre`) | **Alex Rivera** (`@arivera-sre`) | Holds final Go/No-Go authority; leads deployment window; verifies readiness evidence pack. |
| **Operational / Infra Lead** | **John Smith** (`@jsmith-ops`) | **David Chen** (`@dchen-ops`) | Manages Kubernetes cluster state; applies secrets/manifests; executes rollback if triggered. |
| **Application Lead** | **Sarah Jenkins** (`@sjenkins-dev`) | **Michael Scott** (`@mscott-dev`) | Provides tier-3 application support; validates functional endpoints; remediates app code gaps. |
| **On-Call Primary Responder** | **Sam Patel** (`@spatel-oncall`) | **Taylor Reed** (`@treed-oncall`) | Performs active telemetry monitoring during release window + 120 minutes post-deploy. |

---

## 3. Incident Escalation Path & SLA

In the event of an anomaly or degraded performance during deployment, escalation must follow the structured SLA hierarchy below:

```text
[Incident Detected]
   │
   ├── Level 1 (0-5 mins): Primary On-Call Responder (@spatel-oncall)
   │     └── Initial triage, verify pod status & endpoints.
   │
   ├── Level 2 (5-15 mins): Operational Infra Lead & Application Lead
   │     └── Deep-dive logs, verify DB/Redis connections, assess rollback trigger.
   │
   └── Level 3 (15-30 mins): Release Owner & SRE Engineering Manager
         └── Execute formal Rollback Procedure to v2.3; initiate incident incident-postmortem.
```

### SLA Targets
- **Level 1 Acknowledgment**: < 5 minutes
- **Level 2 Technical Triage**: < 15 minutes
- **Level 3 Escalation / Rollback Decision**: < 30 minutes

---

## 4. Communication & Tooling Matrix

| Communication Channel | Purpose | Target Audience |
| :--- | :--- | :--- |
| **Slack `#checkout-api-release`** | Real-time deployment status updates & milestone calls. | Release Team, Engineering |
| **Slack `#ops-incidents`** | Alerting & incident declaration channel. | SRE, On-Call, Management |
| **PagerDuty Service `checkout-api-prod`** | Automated alerting and on-call escalation paging. | Primary On-Call Responder |
| **Status Page (`status.company.com`)** | External customer maintenance & incident announcements. | External Users / Support |

---

## 5. Deployment Handover & Sign-Off Checklist

Pre-deployment handover requires explicit verification of all requirements:

- [x] Operational roles assigned with primary and backup contacts verified.
- [x] Communication channels and PagerDuty routing configured.
- [x] On-call responder active and acknowledged for the release window.
- [ ] **BLOCKER**: Release Readiness Pack signed off by SRE Lead (Pending Risk Remediation).
