# Project 14: Centralized Kubernetes Logging with Grafana Loki & Promtail

## Overview
This project implements lightweight, cloud-native centralized log aggregation on Kubernetes using **Grafana Loki** and **Promtail** deployed via an OCI Helm chart (`loki-stack`). Promtail runs as a cluster-wide `DaemonSet` tailing container logs from `/var/log/pods`, enriching them with Kubernetes namespace, pod, and container labels, and shipping them to Loki for real-time **LogQL** querying inside Grafana.

---

## Centralized Logging Architecture
```text
[Kubernetes Node: /var/log/pods/*.log]
                 │
                 ▼ (DaemonSet File Tailing + K8s Metadata Discovery)
┌────────────────────────────────────────────────────────┐
│ Promtail Agent (loki-promtail)                         │
│  - Attaches namespace, pod & container labels          │
│  - Pushes log streams to http://loki:3100/loki/api/v1/push │
└────────────────────────────────────────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────────────────────┐
│ Grafana Loki (StatefulSet: loki-0, Port 3100)          │
│  - Indexes metadata labels only (ultra-low RAM usage)  │
└────────────────────────────────────────────────────────┘
                 │  (LogQL Queries: {namespace="default"})
                 ▼
┌────────────────────────────────────────────────────────┐
│ Grafana Explore UI (Port 3000)                         │
│  - Unified Metrics (Prometheus) + Logs (Loki)          │
└────────────────────────────────────────────────────────┘
```

---

## Key DevOps & Observability Practices Implemented
* **Label-Only Indexing (`Loki`):** Avoids the heavy JVM and RAM overhead of Elasticsearch by indexing only Kubernetes metadata labels while compressing raw log chunks.
* **Automatic Pod Discovery (`Promtail`):** Runs on every cluster node via `DaemonSet` to automatically discover and ship stdout/stderr logs from new pods without manual sidecars.
* **Unified Observability Glass:** Integrates Loki alongside Prometheus inside Grafana (`http://loki:3100`), enabling engineers to correlate CPU/memory spikes with application logs in one dashboard.

---

## Setup & Usage

### 1. Deploy Loki & Promtail via OCI Helm Chart
```bash
helm upgrade --install loki oci://ghcr.io/grafana/helm-charts/loki-stack \
  --namespace monitoring \
  -f loki-values.yaml
```

### 2. Query Logs in Grafana Explore (LogQL)
* **Data Source URL:** `http://loki:3100`
* **Sample LogQL Queries:**
  * `{namespace="default"}` — Stream all logs from the `default` namespace
  * `{namespace="monitoring", container="grafana"}` — Filter logs for a specific container
