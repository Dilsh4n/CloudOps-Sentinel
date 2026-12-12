# CloudOps Sentinel

**A DevOps-focused Linux infrastructure and application observability project.**

CloudOps Sentinel is a portfolio project for building and operating a small monitoring platform with Python, Docker, Kubernetes, GitHub Actions, GitOps, Prometheus, Grafana, and Terraform. The project is split into three repositories so application code, Kubernetes desired state, and cloud infrastructure can evolve independently.

> **Project status:** The application, container workflow, local K3s deployment, Argo CD reconciliation, Prometheus metrics collection, Grafana dashboards, and Grafana alert-rule provisioning have been implemented and tested in a local Fedora Server VM environment. The Terraform repository has an initial AWS networking foundation, but AWS resources have not yet been provisioned and the public AWS deployment is still in progress.

## Repository map

| Repository | Responsibility |
|---|---|
| [CloudOps-Sentinel](https://github.com/Dilsh4n/CloudOps-Sentinel) | FastAPI application, Prometheus instrumentation, operational scripts, tests, Dockerfile, and application CI workflow. |
| [cloudops-sentinel-gitops](https://github.com/Dilsh4n/cloudops-sentinel-gitops) | Kubernetes manifests, Argo CD Applications, Helm-based monitoring stack configuration, Grafana dashboards, and Grafana alert rules. |
| [CloudOps-Sentinel-infra](https://github.com/Dilsh4n/CloudOps-Sentinel-infra) | Terraform configuration for the AWS infrastructure foundation. |

The main repository is the entry point for the project. The GitOps and infrastructure repositories contain the implementation details for their respective operational layers.

## Project goals

The longer-term goal is to build a central place to observe Linux hosts and the services running on them. The system is designed around two complementary metric sources:

- **Host metrics:** CPU, memory, disk, network, and uptime metrics collected by Prometheus Node Exporter.
- **Application metrics:** HTTP request counts and request-duration metrics exposed by the CloudOps Sentinel FastAPI service.

Prometheus stores and evaluates metrics, while Grafana provides dashboards and alert rules. Kubernetes workloads and monitoring configuration are kept in Git and reconciled by Argo CD.

The current implementation is an MVP foundation rather than a finished multi-server monitoring product. In particular, the standalone Python host agent, a fleet-management workflow, and the AWS deployment remain planned work.

## System design

### End-to-end delivery architecture

The application repository owns the source code and CI pipeline. A successful pull request validates the change. Once a change is merged and pushed to `main`, the workflow publishes a container image to GitHub Container Registry (GHCR), records its immutable digest, and updates the deployment manifest in the GitOps repository. Argo CD then reconciles the cluster to the version declared in Git.

```mermaid
flowchart TD
    DEV[Developer] --> PR[Pull request to main]
    PR --> CI[GitHub Actions CI]
    CI --> Q[Quality checks]
    CI --> T[OS compatibility tests]
    Q --> C[Container build and smoke test]
    T --> C
    C --> G[Final CI Gate]
    G -->|All checks successful| MERGE[Merge to main]
    MERGE --> PUSH[Push workflow on main]
    PUSH --> IMG[Build and publish image to GHCR]
    IMG --> DIGEST[Capture immutable image digest]
    DIGEST --> UPDATE[Update GitOps deployment manifest]
    UPDATE --> GIT[GitOps repository main]
    GIT --> ARGO[Argo CD detects desired-state change]
    ARGO --> K8S[Reconcile Kubernetes Deployment]
```

Pull-request validation builds the container locally but does not publish it. Image publication and the GitOps update are restricted to a successful push to the application repository's `main` branch.

### Runtime and observability architecture

The currently implemented runtime is a single-node local K3s lab. The application is deployed in the `cloudops` namespace. Prometheus and Grafana run in the `monitoring` namespace. Argo CD watches the GitOps repository and manages the declarative resources.

```mermaid
flowchart TB
    subgraph GIT[Git repositories]
      APP[Application repository]
      OPS[GitOps repository]
    end

    subgraph CLUSTER[Local K3s cluster on Fedora Server VM]
      ARGO[Argo CD]
      subgraph APPNS[Namespace: cloudops]
        API[CloudOps Sentinel FastAPI Deployment]
        SVC[ClusterIP Service]
        API --> SVC
      end
      subgraph MON[Namespace: monitoring]
        PROM[Prometheus]
        NODE[Prometheus Node Exporter]
        GRAF[Grafana]
        DASH[Dashboard ConfigMaps]
        ALERT[Alert-rule ConfigMaps]
        GRAF -->|PromQL queries| PROM
        DASH -->|dashboard sidecar| GRAF
        ALERT -->|alert sidecar| GRAF
      end
      ARGO -->|syncs manifests and Helm apps| API
      ARGO --> PROM
      ARGO --> GRAF
      ARGO --> DASH
      ARGO --> ALERT
      SVC -->|/metrics| PROM
      NODE -->|host metrics| PROM
    end

    OPS --> ARGO
    APP -->|CI builds and publishes image| GHCR[GitHub Container Registry]
    GHCR -->|digest pinned in GitOps manifest| API

    subgraph AWS[Future AWS environment - not deployed yet]
      TF[Terraform]
      VPC[VPC, subnets and routing]
      COMPUTE[Application / Kubernetes compute - design pending]
      TF --> VPC
      TF -. planned provisioning .-> COMPUTE
    end
```

### Metrics flow

1. The FastAPI middleware measures each request and records a counter and a duration histogram.
2. The `/metrics` endpoint exposes the metrics in Prometheus exposition format. Scrapes of `/metrics` are deliberately excluded from the application request counters.
3. The Kubernetes Service exposes the application on port `80` and targets container port `8000`. Its Prometheus scrape annotations identify the `/metrics` path.
4. Node Exporter provides host-level metrics for the K3s node.
5. Prometheus scrapes the available targets at a configured 30-second interval.
6. Grafana queries Prometheus for application and host dashboards and evaluates the provisioned alert rules.

## What is implemented

### 1. FastAPI application

The application is a small FastAPI service. Its current HTTP endpoints are:

| Endpoint | Purpose |
|---|---|
| `GET /` | Returns the application name and a basic running message. |
| `GET /health` | Returns a health status and UTC timestamp. Used by container and Kubernetes health checks. |
| `GET /version` | Returns the application version string and a timestamp. |
| `GET /metrics` | Exposes Prometheus metrics. It is hidden from the generated OpenAPI schema. |

The application defines the following custom metrics:

| Metric | Type | Labels | Meaning |
|---|---|---|---|
| `sentinel_http_requests_total` | Counter | `method`, `route`, `status` | Total HTTP requests by method, route, and response status. |
| `sentinel_http_request_duration_seconds` | Histogram | `method`, `route` | HTTP request duration in seconds. |

The middleware uses the resolved route template rather than arbitrary URL paths, which helps avoid high-cardinality labels. The metrics endpoint itself is not counted as application traffic.

### 2. Linux operations and diagnostic scripts

The `scripts/` directory contains practical Python and Bash utilities developed alongside the monitoring platform:

| Script | Purpose |
|---|---|
| `check_environment.sh` | Checks for Python, Git, curl, an active virtual environment, and the FastAPI/Uvicorn dependencies. |
| `collect_system_info.py` | Collects hostname, OS, kernel, logical CPU count, memory, root filesystem usage, and network-interface details. It outputs JSON. |
| `save_system_report.sh` | Runs the system collector, validates the JSON output, and stores the report under `reports/`. |
| `diagnose_service.py` | Inspects a systemd service, lists CPU-sorted processes, and retrieves recent journal entries. |
| `diagnose_server.sh` | Wrapper around the service diagnostic tool. |
| `smoke_test.py` | Calls the `/health` endpoint and validates the HTTP status and JSON health response. |
| `verify_local.sh` | Runs the environment check and the HTTP smoke test. |
| `check_ci.sh` | Runs the Bash syntax, Python compilation, Ruff, and pytest checks used by CI. |

These utilities are operational scripts, not yet a continuously running remote-host agent. The future agent and central fleet-registration workflow are still to be implemented.

### 3. Container image

The Dockerfile uses `python:3.14-slim` and a separate production dependency lock file (`requirements-prod-pinned.txt`). It creates a dedicated `sentinel` system user and runs the application as that non-root user. The image also defines a Docker `HEALTHCHECK` against `/health`.

The runtime listens on port `8000`. Development/test dependencies are kept separate from the production dependency list.

### 4. CI and artifact publication

The main repository's GitHub Actions workflow is `.github/workflows/ci.yaml`. It runs for pull requests targeting `main` and pushes to `main`.

The workflow validates Python and Bash code, runs tests across two Ubuntu runner versions, builds and smoke-tests the container, and then evaluates a final CI gate. Only a successful push to `main` publishes the image to GHCR and updates the GitOps repository.

See the [GitOps repository README](https://github.com/Dilsh4n/cloudops-sentinel-gitops) for the detailed job sequence, artifact lifecycle, pass criteria, and Argo CD behavior.

### 5. Local Kubernetes and GitOps

The project has been deployed to a local K3s cluster running in a Fedora Server VM. Argo CD is installed in the cluster, automated synchronization is enabled for the project Applications, and self-healing is configured so that the cluster can be reconciled back to the desired Git state.

The current application workload is a Kubernetes Deployment with one replica and a ClusterIP Service. The Deployment uses a rolling-update strategy, resource requests and limits, and `/health` readiness and liveness probes. The application image is referenced by digest rather than relying on a mutable tag.

The GitOps repository contains the actual Kubernetes and monitoring configuration: [cloudops-sentinel-gitops](https://github.com/Dilsh4n/cloudops-sentinel-gitops).

### 6. Prometheus and Grafana

Prometheus is deployed from the Prometheus Community Helm chart. The current values configure a 30-second scrape interval, 24-hour retention, a 1 GB retention-size limit, and a 2 GiB persistent volume. Node Exporter is enabled. Alertmanager, Pushgateway, and kube-state-metrics are disabled in the current Helm values.

Grafana is deployed from the Grafana Community Helm chart. It uses Prometheus as its default data source and persistent storage backed by the local-path StorageClass. Dashboard and alert sidecars watch labelled ConfigMaps in the `monitoring` namespace.

The GitOps repository currently provisions two dashboards:

- **Linux overview:** memory usage, CPU usage, network receive/transmit traffic, host uptime, and root filesystem usage.
- **API overview:** HTTP request rate, HTTP 5xx error percentage, p95 request latency, and request rate grouped by API route.

It also provisions Grafana-managed alert rules for high CPU, high memory, and high root-disk utilization. Alert rules are provisioned in Grafana; Prometheus Alertmanager is not currently deployed, and an external notification receiver is not configured in the repository manifests.

## Local development

### Prerequisites

- Linux development environment (the project has been developed in a Fedora Server VM).
- Python 3.14.
- Git and curl.
- Docker, if you want to build and run the container locally.
- Access to a K3s cluster and `kubectl`/Argo CD, if you want to reproduce the Kubernetes deployment.

### Clone and install dependencies

```bash
git clone https://github.com/Dilsh4n/CloudOps-Sentinel.git
cd CloudOps-Sentinel

python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-pinned.txt
```

The pinned development requirements are used by the CI workflow. For a runtime-only environment, install `requirements-prod-pinned.txt` instead.

### Run the API

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

In another terminal:

```bash
curl http://127.0.0.1:8000/
curl http://127.0.0.1:8000/health
curl http://127.0.0.1:8000/version
curl http://127.0.0.1:8000/metrics
```

### Run local checks

With the virtual environment activated and the API running:

```bash
./scripts/verify_local.sh
```

Run the complete CI check script independently:

```bash
bash scripts/check_ci.sh
```

The CI check script performs Bash syntax validation, Python bytecode compilation, Ruff linting, and pytest execution.

### Run the container locally

```bash
docker build -t cloudops-sentinel:local .
docker run --rm -p 8000:8000 cloudops-sentinel:local
```

Then verify the health endpoint:

```bash
curl --fail http://127.0.0.1:8000/health
```

### Run the Linux utilities

```bash
# Print a JSON snapshot of the current host
python scripts/collect_system_info.py

# Save a validated JSON report under reports/
bash scripts/save_system_report.sh

# Inspect a service, its process context, and recent journal entries
python scripts/diagnose_service.py --service sshd.service --lines 20 --top 10

# Run the shell wrapper (defaults to systemd-journald.service)
bash scripts/diagnose_server.sh sshd.service
```

Some diagnostic output depends on the permissions of the user running the command. Run with elevated privileges only when the inspected service or journal requires it.

## Repository layout

```text
CloudOps-Sentinel/
├── .github/
│   └── workflows/
│       └── ci.yaml
├── app/
│   └── main.py
├── scripts/
│   ├── check_ci.sh
│   ├── check_environment.sh
│   ├── collect_system_info.py
│   ├── diagnose_server.sh
│   ├── diagnose_service.py
│   ├── save_system_report.sh
│   ├── smoke_test.py
│   └── verify_local.sh
├── tests/
│   ├── test_api.py
│   ├── test_service.py
│   ├── test_smoke_test.py
│   └── test_system_info.py
├── Dockerfile
├── requirements-dev.txt
├── requirements-pinned.txt
├── requirements-prod-pinned.txt
└── requirements.txt
```

## What remains to be implemented

| Area | Planned work | Why it matters |
|---|---|---|
| Terraform | Complete the AWS network and compute configuration, IAM, security groups, and environment inputs. | Makes the infrastructure repeatable and reviewable as code. |
| Terraform state and automation | Add remote state, state locking, and Terraform validation/plan checks in CI. | Supports safe collaboration and predictable infrastructure changes. |
| AWS deployment | Provision the target AWS environment and deploy the application and observability stack. Final compute choice and topology are still to be finalized. | Moves the project from a local lab to a cloud-hosted implementation. |
| Host agent | Build a Python agent/service that can run on monitored Linux machines and report host information/metrics. | Enables monitoring multiple independent servers rather than only the local Kubernetes node. |
| Fleet management | Add a registration/configuration model for monitored hosts and scrape-target management. | Supports a growing number of monitored systems. |
| Notifications | Configure a real Grafana contact point and notification policy (or an Alertmanager-based design). | Turns alert evaluation into actionable notifications. |
| Edge and access | Add TLS, an ingress/load-balancing approach, authentication, and controlled external access. | Makes the deployed service safer to expose. |
| Supply-chain checks | Add dependency and container vulnerability scanning and, where appropriate, image signing. | Strengthens the image publishing process. |
| Operations | Add backup/restore procedures, documented retention policy, and deployment recovery testing. | Improves operational resilience. |

## Design and security principles

- **Separate concerns:** application source, cluster desired state, and infrastructure code live in separate repositories.
- **Immutable deployment reference:** Kubernetes deploys the image by digest so the desired version is explicit.
- **Automated reconciliation:** Argo CD compares Git with cluster state and self-heals supported resources.
- **Least privilege:** container execution uses a non-root user; Kubernetes workloads have resource requests and limits; CI permissions are scoped by job.
- **Reproducibility:** CI installs pinned dependencies and uses a locked Terraform provider selection.
- **No secrets in Git:** credentials and account-specific values must be supplied through secure local/CI configuration, not committed files.

Before using this as a production service, add external access controls, TLS, notification routing, remote Terraform state, stronger supply-chain checks, and a tested AWS recovery strategy.

## Learning outcomes demonstrated

This project brings together practical work across Python and Bash scripting, Linux service inspection, HTTP APIs, Prometheus instrumentation, Docker image construction, automated testing, GitHub Actions, GHCR, Kubernetes manifests, K3s, Argo CD, Helm, Kustomize, Prometheus, Grafana, and Terraform-based AWS networking.

It is intended to demonstrate the complete engineering workflow—from a code change and automated validation through artifact publication, GitOps-based deployment, and operational monitoring—while keeping unfinished cloud work clearly separated from what has already been implemented.

---

**Related repositories:** [GitOps](https://github.com/Dilsh4n/cloudops-sentinel-gitops) · [Infrastructure](https://github.com/Dilsh4n/CloudOps-Sentinel-infra)
