# Operational Risk Analysis & Gating Matrix

> [!IMPORTANT]
> **Fundamental Release Readiness Rule**: Release readiness is gated by the worst open risk, not the average readiness score. A single unresolved **HIGH** severity operational risk is sufficient to force a strict **NO-GO** release recommendation, regardless of how many other checks pass.

---

## 1. Executive Summary

This risk analysis evaluates operational, architectural, and supply-chain risks associated with shipping **Checkout API v2.4** to production. Each risk is evaluated based on probability, business impact, severity classification, proposed mitigation, and operational ownership.

---

## 2. Risk Matrix & Classification Framework

### Severity Definitions
- **HIGH**: Outage, severe data loss, security compromise, or critical functional failure. Must block release.
- **MEDIUM**: Degraded performance, non-critical functionality impairment, or governance violation. Requires mitigation plan.
- **LOW**: Minor technical debt or documentation gap. Non-blocking.

---

## 3. Operational Risk Register (Detailed Evaluation)

| Risk ID | Risk Description | Severity | Likelihood | Impact Area | Mitigation Strategy | Risk Owner |
| :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **RISK-01** | Missing `DATABASE_URL` & `REDIS_URL` in `k8s/configmap.yaml` | 🔴 **HIGH** | 🔴 **HIGH** | Data Integrity & Availability | Inject credentials via Kubernetes Secrets (`checkout-api-secrets`) prior to deploy. | Infrastructure / SRE Lead |
| **RISK-02** | Misleading Health Probe (`/health` returns 200 OK on fallbacks) | 🔴 **HIGH** | 🔴 **HIGH** | Traffic Routing & Observability | Refactor `app.py` to return HTTP 503 when fallbacks are triggered in production. | Backend Dev Lead |
| **RISK-03** | Omission of Database Client Drivers (`psycopg2-binary`, `redis`) | 🔴 **HIGH** | 🔴 **HIGH** | Runtime Connectivity | Add required client drivers to production `requirements.txt`. | Backend Developer |
| **RISK-04** | Production Container Pollution (`pytest` shipped in Prod image) | 🟡 **MEDIUM** | 🔴 **HIGH** | Security & Container Size | Partition dependencies into `requirements.txt` and `requirements-dev.txt`. | DevOps Engineer |
| **RISK-05** | Floating Base Image Tag (`python:3.11-slim`) | 🟡 **MEDIUM** | 🟡 **MEDIUM** | Build Reproducibility | Pin Docker base image by SHA256 digest in `app/Dockerfile`. | DevOps Engineer |
| **RISK-06** | Manual Manifest Application (`scripts/deploy.sh` lacks pre-flight checks) | 🟡 **MEDIUM** | 🟡 **MEDIUM** | Deployment Reliability | Integrate pre-flight validation checks into CI/CD deployment pipeline. | SRE / Release Manager |

---

## 4. Deep-Dive Risk Analysis

```mermaid
graph TD
    R1[RISK-01: Missing Env Vars] -->|Forces Fallback| R2[SQLite & Dict Fallback]
    R2 -->|Triggers| DataLoss[Data Loss on Pod Restart]
    R2 -->|Triggers| CacheDrift[Cache Drift Across 3 Replicas]
    R3[RISK-02: Flawed Health Probe] -->|Hides Failure| K8s[Kubernetes Cluster Probes]
    K8s -->|Routes Traffic| BrokenPods[Routes User Traffic to Broken Pods]
    
    style R1 fill:#ff9999,stroke:#ff0000
    style R3 fill:#ff9999,stroke:#ff0000
    style DataLoss fill:#ff4d4d,stroke:#990000
```

### Risk 1: Missing Database & Redis Production Credentials (RISK-01)
- **Root Cause**: Developers omitted `DATABASE_URL` and `REDIS_URL` from `k8s/configmap.yaml`.
- **Operational Impact**: Pods fall back to ephemeral in-memory SQLite and local Python dictionary cache. On pod restarts, all user carts and transaction histories disappear. Replicas operate out of sync.
- **Verdict**: **RELEASE BLOCKER**.

### Risk 2: Misleading Health Probe Status (RISK-02)
- **Root Cause**: `app.py` returns HTTP status `200 OK` for `/health` even when database and cache fallbacks are active.
- **Operational Impact**: Kubernetes liveness and readiness probes succeed, falsely reporting container health. Load balancers continue routing real user traffic to degraded pods.
- **Verdict**: **RELEASE BLOCKER**.

### Risk 3: Omission of PostgreSQL/Redis Database Drivers (RISK-03)
- **Root Cause**: `requirements.txt` only lists `Flask`, `gunicorn`, and `pytest`. It omits PostgreSQL socket adapters (`psycopg2-binary`).
- **Operational Impact**: Even if environment variables are provided, runtime connection to external PostgreSQL databases will fail with `ImportError`.
- **Verdict**: **RELEASE BLOCKER**.

### Risk 4: Production Container Bundle Pollution (RISK-04)
- **Root Cause**: `pytest==8.0.2` is installed into the production image via `requirements.txt`.
- **Operational Impact**: Enlarges container image attack surface and violates minimum privilege/software isolation principles.
- **Verdict**: Requires remediation before final sign-off.

---

## 5. Risk-Gated Verdict Summary

```text
[Risk Evaluation Gate]
  ├── RISK-01 (Missing Config Secrets)   --> 🔴 HIGH (BLOCKER)
  ├── RISK-02 (Flawed Health Probe)      --> 🔴 HIGH (BLOCKER)
  ├── RISK-03 (Missing DB Driver)        --> 🔴 HIGH (BLOCKER)
  ├── RISK-04 (Dev Package Pollution)    --> 🟡 MEDIUM
  ├── RISK-05 (Floating Docker Tag)      --> 🟡 MEDIUM
  └── RISK-06 (Manual Deployment Script) --> 🟡 MEDIUM

Gating Rule: Release Status = MIN(All Risk Statuses)
Overall Release Status: 🔴 NO-GO (3 HIGH Severity Blockers Active)
```
