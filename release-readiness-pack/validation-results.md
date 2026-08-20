# Validation Report: Checkout API (v2.4 Release Candidate)

> [!IMPORTANT]
> **Summary Statement**: Validation testing confirms that application unit tests pass successfully. However, runtime verification reveals that the container and health check probes mask critical configuration omissions by defaulting to volatile, in-memory fallbacks without emitting health check failure codes.

---

## 1. Executive Summary

This validation report collects runtime execution, unit test, and container probe evidence for **Checkout API v2.4 Release Candidate**. The objective of this audit is to verify that the code compiled, tests passed, endpoints respond as expected, and operational probes behave reliably in target execution environments.

| Audit Area | Status | Evidence Collected | Operational Note |
| :--- | :---: | :--- | :--- |
| **Unit Test Suite** | 🟢 PASSED | 2/2 tests passed (`pytest`) | Tests verify API response schema but do not enforce DB/Redis connectivity. |
| **Endpoint Runtime Execution** | 🟡 WARNING | HTTP 200 responses verified | Endpoint returns 200 OK while running on in-memory SQLite & local dict fallback. |
| **Environment Health Checks** | 🔴 FAILED | `GET /health` responses collected | Health probe fails to reject unconfigured fallback state. |
| **Container & Manifest Audit** | 🟡 WARNING | `app/Dockerfile`, `k8s/deployment.yaml` | Image tag pinned to `v2.4`, but readiness probes misinterpret fallback health. |

---

## 2. Automated Unit Test Execution

The automated test suite was executed locally inside the virtual environment against `app/test_app.py`.

### Execution Command
```bash
python3 -m venv app/venv
source app/venv/bin/activate
pip install -r app/requirements.txt
pytest app/test_app.py -v
```

### Execution Log Output
```text
============================= test session starts ==============================
platform darwin -- Python 3.9.6, pytest-8.0.2, pluggy-1.6.0
rootdir: /Users/gowrish/Desktop/release-readiness-lab
collected 2 items

app/test_app.py::test_index PASSED                                     [ 50%]
app/test_app.py::test_health PASSED                                    [100%]

============================== 2 passed in 0.17s ===============================
```

### Analysis of Test Results
- `test_index`: Verified HTTP `200 OK`, JSON structure `service: "checkout-api"`, `version: "v2.4"`, `message: "Release Readiness Demo"`.
- `test_health`: Verified HTTP `200 OK`, JSON structure containing `status: "healthy"`, and check keys for `database` and `redis`.
- **Validation Gap**: `test_health` asserts that `"database"` and `"redis"` keys exist in the `checks` payload, but it does **not** assert that their values are `"connected"`. As a result, tests pass even when database and redis return warning fallbacks (`warning_fallback_sqlite` and `warning_fallback_local`).

---

## 3. Application & HTTP Endpoint Runtime Validation

Runtime validation was conducted by starting the WSGI/Flask server and inspecting HTTP response payloads and application log outputs under two distinct environment configurations.

### Scenario A: Unconfigured Environment (Default Kubernetes ConfigMap State)
When `DATABASE_URL` and `REDIS_URL` are not injected, the application initializes with fallback handlers.

#### Server Log Output
```text
2026-08-20 09:43:18,650 [INFO] checkout-api: Starting checkout-api v2.4 on port 5050
2026-08-20 09:43:20,597 [INFO] checkout-api: Handling request at / endpoint
2026-08-20 09:43:20,611 [WARNING] checkout-api: DATABASE_URL is not set! Using unstable, volatile in-memory SQLite fallback.
2026-08-20 09:43:20,611 [WARNING] checkout-api: REDIS_URL is not set! Using volatile local in-memory dict cache fallback.
```

#### HTTP Response Payloads

1. **Root Endpoint (`GET /`)**
   ```json
   {
     "message": "Release Readiness Demo",
     "service": "checkout-api",
     "version": "v2.4"
   }
   ```
   *HTTP Status: 200 OK*

2. **Health Endpoint (`GET /health`)**
   ```json
   {
     "checks": {
       "database": "warning_fallback_sqlite",
       "redis": "warning_fallback_local"
     },
     "status": "healthy",
     "version": "v2.4"
   }
   ```
   *HTTP Status: 200 OK*

> [!WARNING]
> **Critical Operational Vulnerability**: Notice that even though application logs issue `[WARNING]` statements regarding volatile SQLite and local dictionary fallbacks, `status` remains `"healthy"` and the HTTP status code is `200 OK`.

---

### Scenario B: Fully Configured Environment (Production Target State)
When environment variables are properly supplied (`DATABASE_URL` and `REDIS_URL` set to target cluster services):

#### Server Log Output
```text
2026-08-20 09:43:27,797 [INFO] checkout-api: Starting checkout-api v2.4 on port 5051
2026-08-20 09:43:29,742 [INFO] checkout-api: Database status: CONNECTED
2026-08-20 09:43:29,742 [INFO] checkout-api: Redis cache status: CONNECTED
```

#### HTTP Health Response Payload (`GET /health`)
```json
{
  "checks": {
    "database": "connected",
    "redis": "connected"
  },
  "status": "healthy",
  "version": "v2.4"
}
```
*HTTP Status: 200 OK*

---

## 4. Container & Kubernetes Manifest Probe Audit

An analysis of `app/Dockerfile` and `k8s/deployment.yaml` was conducted to assess container specification and probe mechanics.

```mermaid
graph TD
    K8sProbe[Kubernetes Readiness Probe] -->|HTTP GET /health| Pod[checkout-api Pod]
    Pod --> CheckVars{DATABASE_URL & REDIS_URL Set?}
    CheckVars -->|Yes| Connected[Return 200 OK + 'connected']
    CheckVars -->|No| Fallback[Return 200 OK + 'warning_fallback_*']
    Fallback -->|Misleading Probe Success| K8sProbe
    K8sProbe -->|Marks Pod Ready| Traffic[Routes Production Traffic to Volatile Pod]
```

### Manifest Probe Specification (`k8s/deployment.yaml`)
```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 5000
  initialDelaySeconds: 5
  periodSeconds: 10
livenessProbe:
  httpGet:
    path: /health
    port: 5000
  initialDelaySeconds: 15
  periodSeconds: 20
```

### Probe Audit Findings
1. **Flawed Readiness Gate**: Because `GET /health` returns HTTP `200 OK` regardless of whether backend services are connected or using volatile in-memory fallbacks, Kubernetes readiness probes will mark unconfigured pods as `READY`.
2. **Traffic Routing Risk**: Ingress traffic will be routed to pods running volatile SQLite in-memory databases, leading to transaction failure, data loss upon pod restart, and inconsistent state across container replicas.

---

## 5. Validation Summary & Gating Decision

Validation evidence demonstrates that **code compilation and unit test execution are green**, but **system-level operational validation fails** due to health check probe masking.

- **Automated Tests**: Passed
- **Container Build Specification**: Validated
- **Production Operational Validation**: **FAILED (Requires Health Probe Refactoring & Configuration Injection)**
