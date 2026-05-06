# Blue-Green Deployment Lab (Docker + Nginx)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

## Overview

This repository includes a fully runnable lab where traffic is switched between two containerized versions without stopping the service.

It anticipates how Kubernetes performs rolling updates internally by implementing the same logic manually.

It implements a manual blue/green deployment strategy using Docker and Nginx to understand how zero-downtime releases work in practice.

Instead of relying on orchestration tools, this lab focuses on the underlying mechanics:

- running two application versions simultaneously 
- validating a new version before exposing it 
- switching traffic at the reverse proxy level 
- maintaining immediate rollback capability 

The same logic is later **automated by Kubernetes**, but here it is implemented manually to make the behavior explicit and observable.

---

## Objective

Move from a naive deployment approach:

```
stop → deploy → restart
```

(which introduces downtime)

to a controlled strategy:

```
deploy alongside → validate → switch traffic
```

(with no service interruption)

---

## Architecture

```
                 ┌──────────────┐
                 │   Client     │
                 └──────┬───────┘
                        │
                        ▼
               ┌────────────────┐
               │     Nginx      │
               │ Reverse Proxy  │
               └──────┬─────────┘
                      │
        ┌─────────────┴─────────────┐
        ▼                           ▼
┌──────────────┐           ┌──────────────┐
│  app-blue    │           │  app-green   │
│ (current)    │           │ (new version)│
│   :8082      │           │   :8083      │
└──────────────┘           └──────────────┘
```

## Quick Start

### Start the lab

Start all services (blue, green, nginx):

```bash
docker compose up -d --build
```

### Test current state (BLUE)

```bash
curl http://localhost:8080
curl http://localhost:8082
curl http://localhost:8083
```

---

## Deploy New Version (GREEN)

### Modify the application

```bash
nano app/index.html
```

Change:

```text
Version: BLUE
```

to:

```text
Version: GREEN
```

---

### Rebuild only GREEN

```bash
docker compose up -d --build app-green
```

### Test GREEN directly

```bash
curl http://localhost:8083
```

---

## Switch Traffic to GREEN

### Update upstream

```bash
nano nginx/upstream.conf
```

Change:

```nginx
server app-blue:80;
```

to:

```nginx
server app-green:80;
```

---

### Apply configuration (zero downtime)

```bash
docker exec bluegreen-nginx nginx -t
docker exec bluegreen-nginx nginx -s reload
```

---

## Rollback to BLUE

```bash
nano nginx/upstream.conf
```

```nginx
server app-blue:80;
```

```bash
docker exec bluegreen-nginx nginx -t
docker exec bluegreen-nginx nginx -s reload
```
---

## Deployment Workflow

1. **BLUE serves production traffic** 
2. **GREEN is deployed independently** 
3. **GREEN is tested via direct access (port 8083)** 
4. If healthy → **traffic is switched via Nginx** 
5. Nginx performs a **graceful reload (no interruption)** 
6. **BLUE remains available for instant rollback** 

---

## Demo

The following screenshots show the deployment lifecycle and traffic switching in action.

### Initial state (BLUE)

![blue](./screenshots/blue.png)

### New version deployed (GREEN)

![green](./screenshots/green.png)

### Traffic switched

![switch](./screenshots/switch.png)

---

## Traffic Control (Nginx)

Nginx acts as a **traffic switch**, not as an application server.

### Base routing (`nginx.conf`)

```
proxy_pass http://active_app;
```

### Active target (`upstream.conf`)

```
upstream active_app {
    server app-blue:80;
}
```

### Switch to new version

```
server app-green:80;
```

Apply change:

```
docker exec bluegreen-nginx nginx -t
docker exec bluegreen-nginx nginx -s reload
```

Configuration is reloaded **without restarting the service**.

---

## Rollback Strategy

Rollback is immediate:

```
server app-blue:80;
```

```
docker exec bluegreen-nginx nginx -t
docker exec bluegreen-nginx nginx -s reload
```

Traffic returns to the previous version instantly.

---

## Why This Matters

This lab focuses on **deployment safety** rather than specific tools.

Key concepts:

- environment isolation (blue vs green) 
- controlled rollout 
- traffic-level switching 
- failure containment 
- instant rollback 

These are fundamental in real production systems.

---

## Mapping to Kubernetes

This manual setup directly maps to Kubernetes behavior.

This demonstrates that Kubernetes does not introduce a new concept, but automates an existing deployment pattern.

### Conceptual Mapping

| LAB | Kubernetes |
|-----|-----------|
| app-blue container | old pods |
| app-green container | new pods |
| Nginx reverse proxy | Service |
| upstream.conf | internal routing |
| manual switch | rolling update |

---

## What Kubernetes Actually Does

When applying a new deployment:

```
kubectl apply -f deployment.yaml
```

Kubernetes does **not** stop the application.

Instead:

1. creates new pods (new version) 
2. waits until they are READY 
3. routes traffic to the new pods 
4. removes old pods 

---

## Same Logic, Different Level

### This Lab (manual)

```
green → deployed (docker compose up -d --build app-green)
green → validated
nginx → traffic switched
```

### Kubernetes (automated)

```
new pods → created
new pods → validated (readinessProbe)
Service → routes traffic
old pods → terminated
```

The logic is identical — Kubernetes **automates and scales it**.

---

## Next Step

This lab will be extended into a Kubernetes-based implementation, where the same deployment logic will be fully automated.

- containers → Pods 
- Nginx → Service / Ingress 
- manual switch → rolling updates 
- healthcheck → readinessProbe 

---

## Key Takeaway

> Kubernetes is not magic. 
> It automates proven deployment patterns like blue/green and rolling updates.

Understanding this lab means understanding:

```
how zero-downtime deployments actually work
```

---

## Skills Demonstrated

- Docker containerization 
- multi-container orchestration (Docker Compose) 
- reverse proxy configuration (Nginx) 
- blue/green deployment strategy 
- zero-downtime release design 
- rollback mechanisms 
- infrastructure reasoning 
- understanding of deployment patterns used in Kubernetes environments

---

## Final Note

Many tutorials focus on *how* to deploy.

This project focuses on **why modern deployment strategies are designed this way**.

---

## Author

**Gabriele Ventura** 
Linux / Infrastructure / DevOps 
London, UK 

- LinkedIn: https://www.linkedin.com/in/gabriele-ventura-6b549829b/
- GitHub: https://github.com/gabrieleventura
