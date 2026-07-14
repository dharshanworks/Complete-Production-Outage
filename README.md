# Exercise 15 – Complete Production Outage

## Overview

This exercise simulates a production outage caused by a Redis password rotation that was not synchronized with the application.

The objective is to perform a complete Root Cause Analysis (RCA) by investigating:

- ArgoCD
- Secret Manager
- External Secrets
- Kubernetes Secret
- Application
- Redis

---

## Scenario

### Timeline

| Time | Event |
|--------|--------|
| 08:55 | Secret rotated in Secret Manager |
| 09:00 | Deployment completed |
| 09:05 | Application started returning HTTP 503 |

### Evidence

| Component | Status |
|------------|---------|
| ArgoCD | Healthy |
| Pods | Running |
| Ingress | Healthy |
| Application Logs | Cannot connect to Redis |
| Redis Logs | Authentication failed |
| Secret Manager | Secret rotated at 08:55 |

---

## Root Cause

The Redis password was rotated, but the application continued using the old password stored in the Kubernetes Secret.

As a result:

1. Application attempted to connect using an outdated password.
2. Redis rejected authentication requests.
3. Application lost access to Redis.
4. Users received HTTP 503 errors.

---

## Architecture

```text
Secret Manager
      │
      ▼
External Secrets
      │
      ▼
Kubernetes Secret
      │
      ▼
Application
      │
      ▼
Redis
```

---

## Deployment

### Deploy Redis

```bash
kubectl apply -f redis.yaml
```

### Create Secret

```bash
kubectl apply -f secret.yaml
```

### Deploy Application

```bash
kubectl apply -f app.yaml
```

---

## Verification

Check application logs:

```bash
kubectl logs deployment/app
```

Expected output:

```text
PONG
PONG
PONG
```

---

## Simulate Outage

Rotate Redis password:

```bash
kubectl exec deployment/redis -- redis-cli -a oldpassword CONFIG SET requirepass newpassword
```

Verify application failure:

```bash
kubectl logs deployment/app
```

Expected output:

```text
AUTH failed
NOAUTH Authentication required
```

---

## Investigation

Check application logs:

```bash
kubectl logs deployment/app
```

Check Redis logs:

```bash
kubectl logs deployment/redis
```

Check Kubernetes Secret:

```bash
kubectl get secret app-secret -o yaml
```

---

## Resolution

Update Kubernetes Secret:

```bash
kubectl create secret generic app-secret --from-literal=REDIS_PASSWORD=newpassword -o yaml --dry-run=client | kubectl apply -f -
```

Restart application:

```bash
kubectl rollout restart deployment app
```

Verify recovery:

```bash
kubectl logs deployment/app
```

Expected output:

```text
PONG
PONG
PONG
```

---

## Learning Outcomes

- Root Cause Analysis (RCA)
- Kubernetes Secrets Management
- Redis Authentication Troubleshooting
- Secret Rotation Failures
- Production Incident Investigation

---

## Demo Video

🎥 **Demo Recording:**

https://drive.google.com/file/d/1yIBziSkL5FjTgJ-O9EI2wNGTzkDIRi-N/view?usp=sharing

---

## Author

**Justus Faby Jeyakumar**

GitHub: https://github.com/JustusFaby
