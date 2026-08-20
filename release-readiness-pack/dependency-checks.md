# Dependency Audit & Compatibility Verification

> [!WARNING]
> **Audit Finding**: While direct dependencies in `app/requirements.txt` use exact version pinning (`==`), the dependency list is critically incomplete: it lacks required database drivers (`psycopg2-binary`) and Redis adapters (`redis`), while improperly embedding development testing tools (`pytest`) into the production build artifact.

---

## 1. Executive Summary

This document performs a supply chain, version compatibility, and runtime requirement audit for **Checkout API v2.4**. The declared Python packages in `app/requirements.txt` are evaluated against system specifications documented in `docs/architecture.md` and Docker container settings in `app/Dockerfile`.

---

## 2. Declared Dependency Audit Matrix

The current `app/requirements.txt` file contains:
```text
Flask==3.0.2
gunicorn==22.0.0
pytest==8.0.2
```

### Audit Matrix

| Package Name | Declared Version | Architecture Spec (`docs/architecture.md`) | Pinning Quality | License / Security Risk | Operational Status |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `Flask` | `3.0.2` | Flask 3.0.2 | 🟢 Exact (`==`) | Low (BSD-3-Clause) | 🟢 **COMPATIBLE** |
| `gunicorn` | `22.0.0` | Gunicorn 22.0.0 | 🟢 Exact (`==`) | Low (MIT) | 🟢 **COMPATIBLE** |
| `pytest` | `8.0.2` | Not specified for Prod | 🔴 Exact (`==`) | Low (MIT) | 🔴 **PROD POLLUTION** (Dev tool shipped in Prod) |
| `psycopg2-binary` | 🔴 **MISSING** | PostgreSQL Adapter | 🔴 None | N/A | 🔴 **CRITICAL MISSING DRIVER** |
| `redis` | 🔴 **MISSING** | Redis Cache Driver | 🔴 None | N/A | 🔴 **CRITICAL MISSING DRIVER** |

---

## 3. Critical Missing Runtime Dependencies

As documented in `docs/architecture.md`, Checkout API connects to external PostgreSQL and Redis services:

```mermaid
graph LR
    App[app.py / Gunicorn] -->|Requires psycopg2| DB[(PostgreSQL Database)]
    App -->|Requires redis-py| Cache[(Redis Cache)]
```

### 1. PostgreSQL Database Driver (`psycopg2-binary`)
- **Gap**: Python's standard library does not provide PostgreSQL socket drivers. If `DATABASE_URL` is set to `postgresql://...`, Flask/Python will throw an `ImportError` or database initialization failure unless `psycopg2-binary` or `psycopg` is installed.
- **Remediation**: Add `psycopg2-binary==2.9.9` to production `requirements.txt`.

### 2. Redis Cache Client (`redis`)
- **Gap**: Connecting to Redis requires the standard `redis` Python library.
- **Remediation**: Add `redis==5.0.3` to production `requirements.txt`.

---

## 4. Production vs. Development Dependency Separation

`pytest==8.0.2` is currently included in `app/requirements.txt`, causing Docker to install test framework libraries into the production container during build (`RUN pip install --no-cache-dir -r requirements.txt`).

> [!IMPORTANT]
> **Production Hygiene & Security Best Practice**:
> Including test runners and mocking libraries in production container images increases image size and expands the security attack surface. Dependencies must be partitioned into two distinct manifests:

### Recommended `app/requirements.txt` (Production Runtime Only)
```text
Flask==3.0.2
gunicorn==22.0.0
psycopg2-binary==2.9.9
redis==5.0.3
```

### Recommended `app/requirements-dev.txt` (CI / Testing Only)
```text
-r requirements.txt
pytest==8.0.2
pytest-cov==4.1.0
```

---

## 5. Container Base Image & Transitive Lockfile Audit

### 1. Base Image Pinning (`app/Dockerfile`)
- **Current**: `FROM python:3.11-slim`
- **Issue**: `3.11-slim` is a floating tag. Sub-version updates or Debian package refreshes in upstream Docker Hub can lead to non-reproducible builds.
- **Remediation**: Pin base image using specific version tag and SHA256 digest:
  ```dockerfile
  FROM python:3.11.8-slim@sha256:d8c52084795326779b5c3e66014e7a8e57ef7cf8e0e7a2b972e2cfc05574eb69
  ```

### 2. Transitive Dependency Lockfile (`requirements.lock`)
- While top-level packages are pinned, underlying sub-dependencies (`Werkzeug`, `Jinja2`, `itsdangerous`, `click`, `blinker`, `markupsafe`) are resolved dynamically during `pip install`.
- **Remediation**: Generate and commit a compiled `requirements.lock` via `pip-compile` to enforce 100% deterministic builds across environments.

---

## 6. Dependency Audit Checklist Sign-Off

- [x] Top-level requirements inspection completed.
- [x] System architecture alignment check completed.
- [ ] **BLOCKER**: Add missing `psycopg2-binary` package to `requirements.txt`.
- [ ] **BLOCKER**: Add missing `redis` client package to `requirements.txt`.
- [ ] **BLOCKER**: Separate `pytest` out of production image manifest.
- [ ] **BLOCKER**: Pin Docker base image digest in `Dockerfile`.
