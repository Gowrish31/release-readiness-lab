# Configuration & Environment Verification Checklist

> [!CAUTION]
> **Audit Finding**: Critical environment variables `DATABASE_URL` and `REDIS_URL` are missing from `k8s/configmap.yaml`. Deploying candidate v2.4 in its current state causes application pods to operate in a degraded state with ephemeral in-memory storage, resulting in severe operational instability and data loss.

---

## 1. Executive Summary

This checklist inspects the configuration requirements for **Checkout API v2.4**, comparing application expectations (`app/app.py`), declared Kubernetes manifests (`k8s/configmap.yaml`, `k8s/deployment.yaml`), and target production environment architecture (`docs/architecture.md`).

---

## 2. Environment Variable Inventory & Audit Matrix

The application retrieves operational parameters from environment variables (`os.getenv`). The matrix below details the audit status of each configuration key:

| Variable Name | Required | Default / Fallback in Code | Configured in ConfigMap | Production Target Value | Operational Audit Status |
| :--- | :---: | :--- | :---: | :--- | :---: |
| `PORT` | Yes | `5000` | `"5000"` | `5000` | 🟢 **VERIFIED** |
| `LOG_LEVEL` | Yes | `"INFO"` | `"info"` | `"INFO"` or `"WARNING"` | 🟢 **VERIFIED** |
| `DATABASE_URL` | **CRITICAL** | `warning_fallback_sqlite` (In-memory SQLite) | 🔴 **MISSING** | `postgresql://<user>:<pwd>@postgres-service:5432/checkout_db` | 🔴 **FAILED (CRITICAL GAP)** |
| `REDIS_URL` | **CRITICAL** | `warning_fallback_local` (Local Dict Cache) | 🔴 **MISSING** | `redis://redis-service:6379/0` | 🔴 **FAILED (CRITICAL GAP)** |

---

## 3. Detailed Source Code & Manifest Code Inspection

### Application Code Analysis (`app/app.py`)
```python
27:     db_url = os.getenv("DATABASE_URL")
28:     redis_url = os.getenv("REDIS_URL")
...
32:     if db_url:
33:         db_status = "connected"
34:         logger.info("Database status: CONNECTED")
35:     else:
36:         db_status = "warning_fallback_sqlite"
37:         logger.warning("DATABASE_URL is not set! Using unstable, volatile in-memory SQLite fallback.")
...
41:     if redis_url:
42:         redis_status = "connected"
43:         logger.info("Redis cache status: CONNECTED")
44:     else:
45:         redis_status = "warning_fallback_local"
46:         logger.warning("REDIS_URL is not set! Using volatile local in-memory dict cache fallback.")
```

### Manifest Code Analysis (`k8s/configmap.yaml`)
```yaml
1: apiVersion: v1
2: kind: ConfigMap
3: metadata:
4:   name: checkout-api-config
5:   namespace: checkout-system
6: data:
7:   LOG_LEVEL: "info"
8:   PORT: "5000"
9:   # Note: Developers forgot to include DATABASE_URL and REDIS_URL here.
10:  # This causes the application to default to volatile, in-memory SQLite and local cache.
```

---

## 4. Operational Risk & Environment Mismatch Analysis

### Operational Impact of Missing Variables

1. **State Loss on Pod Restart**:
   - The in-memory SQLite database (`sqlite:///:memory:`) resides exclusively inside container RAM. When a pod restarts, scales down, or is rescheduled by Kubernetes, all transaction history, cart states, and checkout records are **permanently lost**.
2. **State Inconsistency Across Replicas**:
   - The deployment specification defines `replicas: 3`. With local dictionary fallback, Pod 1, Pod 2, and Pod 3 maintain separate, isolated local caches. A user session routed to Pod 1 will not share state with Pod 2, leading to order corruption and intermittent checkout failures.
3. **Database Connection Impairment**:
   - As documented in `docs/architecture.md`, the production architecture relies on PostgreSQL and Redis services. Running without database environment variables isolates the application from external persistent stores.

---

## 5. Security & Secret Governance Boundaries

> [!IMPORTANT]
> **Secret Management Best Practice**:
> `DATABASE_URL` contains sensitive database user credentials and host secrets. Storing cleartext database credentials inside a standard Kubernetes `ConfigMap` violates security governance standards. 
> - Non-sensitive configuration (`PORT`, `LOG_LEVEL`) belongs in `ConfigMap`.
> - Sensitive credentials (`DATABASE_URL`, `REDIS_URL`) **must** be stored in a Kubernetes `Secret` (`checkout-api-secrets`).

---

## 6. Required Remediation Specifications

To reach release readiness, the following Kubernetes manifest remediations must be applied prior to deployment:

### 1. Updated `k8s/configmap.yaml` (Non-Sensitive Settings)
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: checkout-api-config
  namespace: checkout-system
data:
  LOG_LEVEL: "info"
  PORT: "5000"
```

### 2. New `k8s/secret.yaml` (Sensitive Credentials)
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: checkout-api-secrets
  namespace: checkout-system
type: Opaque
stringData:
  DATABASE_URL: "postgresql://checkout_user:SecureProdPass123!@postgres-service.checkout-system.svc.cluster.local:5432/checkout_db"
  REDIS_URL: "redis://redis-service.checkout-system.svc.cluster.local:6379/0"
```

### 3. Updated `k8s/deployment.yaml` Env Injection
```yaml
        envFrom:
        - configMapRef:
            name: checkout-api-config
        - secretRef:
            name: checkout-api-secrets
```

---

## 7. Configuration Checklist Verification Sign-Off

- [x] Application environment variable inspection complete (`app.py`).
- [x] ConfigMap manifest inspection complete (`k8s/configmap.yaml`).
- [ ] **BLOCKER**: Production `DATABASE_URL` missing from cluster secrets.
- [ ] **BLOCKER**: Production `REDIS_URL` missing from cluster secrets.
- [ ] **BLOCKER**: Deployment manifest updated to reference secret specs.
