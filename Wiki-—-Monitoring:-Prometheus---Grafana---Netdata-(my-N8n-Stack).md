# Monitoring: Prometheus + Grafana + Netdata (My\_N8N\_Stack)

> Scope: End‑to‑end monitoring for this stack using **Prometheus** (metrics), **Grafana** (dashboards), and **Netdata** (host health). Includes full example configs that match your compose (ports & service names). **No workflows.**

---

## What you get

* 📊 **Dashboards** for CPU, memory, disk, container health
* ✅ **Target health** via Prometheus `/targets`
* 🔎 **Host insights** from Netdata (browser at host `:3100`, internal `:19999`)
* 🧩 Support for exporters: **node-exporter**, **postgres-exporter**, **redis-exporter**, **blackbox-exporter**

> From your compose: Prometheus `:9090`, Grafana container `:3000` (host `:3200`), Netdata container `:19999` (host `:3100`). Exporters: node `:9100`, postgres `:9187`, redis `:9121`, blackbox `:9115`.

---

## File layout (recommended)

Add these folders to your repo (if not present) so files persist via volumes/mounts:

```
./prometheus/
  prometheus.yml
  rules.yml
./grafana/
  provisioning/
    datasources/
      prometheus.yaml
    dashboards/
      dashboards.yaml
  dashboards/
    starter-system.json  # optional minimal dashboard example
```

Make sure your `docker-compose.yml` mounts these paths into Prometheus and Grafana (datasources & dashboards provisioning). If your compose already provisions them, keep its paths as the source of truth.

---

## Prometheus config (full example)

Create **`prometheus/prometheus.yml`**:

```yaml
# prometheus/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/rules.yml

scrape_configs:
  # Prometheus self-scrape
  - job_name: 'prometheus'
    static_configs:
      - targets: ['prometheus:9090']

  # Host/node metrics
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  # Postgres metrics (via postgres_exporter)
  - job_name: 'postgres-exporter'
    static_configs:
      - targets: ['postgres-exporter:9187']

  # Redis metrics (via redis_exporter)
  - job_name: 'redis-exporter'
    static_configs:
      - targets: ['redis-exporter:9121']

  # Netdata (Prometheus format endpoint)
  - job_name: 'netdata'
    metrics_path: /api/v1/allmetrics
    params:
      format: ['prometheus']
    static_configs:
      - targets: ['netdata:19999']

  # HTTP health checks (blackbox-exporter)
  - job_name: 'blackbox'
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - http://n8n:6789
          - http://grafana:3000
          - http://prometheus:9090
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter:9115
```

Optional **`prometheus/rules.yml`** (alerts if you add Alertmanager later; still useful for recording rules):

```yaml
# prometheus/rules.yml
# Recording example: system load 1m
recording_rules:
  - record: job:cpu_utilization:avg_rate5m
    expr: avg(rate(node_cpu_seconds_total{mode!="idle"}[5m])) by (instance)

# Alert examples (active but only visible in /rules until you wire Alertmanager)
groups:
  - name: basic_targets
    rules:
      - alert: TargetDown
        expr: up == 0
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Target down (instance {{ $labels.instance }})"
          description: "Prometheus target is down."
  - name: postgres
    rules:
      - alert: PostgresDown
        expr: pg_up == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Postgres down"
          description: "Postgres exporter reports pg_up == 0."
```

> Retention: you can set via compose args (e.g., `--storage.tsdb.retention.time=15d`). If your compose uses `PROM_RETENTION_DAYS`, keep that as the single source of truth.

---

## Grafana provisioning

### Datasource (Prometheus)

Create **`grafana/provisioning/datasources/prometheus.yaml`**:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    jsonData:
      httpMethod: GET
    editable: true
```

### Auto‑load dashboards

Create **`grafana/provisioning/dashboards/dashboards.yaml`**:

```yaml
apiVersion: 1
providers:
  - name: "Starter Dashboards"
    orgId: 1
    folder: "My_N8N_Stack"
    type: file
    disableDeletion: false
    updateIntervalSeconds: 30
    options:
      path: /var/lib/grafana/dashboards
```

Place JSON files in **`grafana/dashboards/`**; mount that folder to `/var/lib/grafana/dashboards`.

### Minimal dashboard (optional)

Save **`grafana/dashboards/starter-system.json`** (tiny example):

```json
{
  "annotations": {"list": []},
  "editable": true,
  "fiscalYearStartMonth": 0,
  "graphTooltip": 0,
  "id": null,
  "links": [],
  "panels": [
    {
      "type": "timeseries",
      "title": "CPU Utilization (avg)",
      "gridPos": {"h": 8, "w": 24, "x": 0, "y": 0},
      "targets": [
        {"expr": "avg(rate(node_cpu_seconds_total{mode!='idle'}[5m]))", "legendFormat": "{{instance}}"}
      ]
    },
    {
      "type": "timeseries",
      "title": "Memory Usage",
      "gridPos": {"h": 8, "w": 24, "x": 0, "y": 8},
      "targets": [
        {"expr": "1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)", "legendFormat": "{{instance}}"}
      ]
    },
    {
      "type": "stat",
      "title": "Targets Up",
      "gridPos": {"h": 4, "w": 6, "x": 0, "y": 16},
      "targets": [
        {"expr": "sum(up)"}
      ]
    }
  ],
  "schemaVersion": 38,
  "style": "dark",
  "tags": ["starter"],
  "templating": {"list": []},
  "time": {"from": "now-6h", "to": "now"},
  "timezone": "",
  "title": "Starter — System Health",
  "version": 1
}
```

> On first run, if Grafana’s admin/password aren’t set in env, set them via UI or env (`GF_SECURITY_ADMIN_USER/PASSWORD`).

---

## Verify everything

1. **Prometheus targets** → `http://localhost:9090/targets` — expect all jobs **UP**.
2. **Grafana** → `http://localhost:3200` (or your mapped port) → **Data sources** shows Prometheus **Default**.
3. **Netdata** → `http://localhost:3100` host UI loads with live host metrics.

If using Cloudflare, use `https://<hostname>` equivalents and ensure Access policies permit you.

---

## Useful PromQL snippets

* **CPU (avg)**: `avg(rate(node_cpu_seconds_total{mode!="idle"}[5m]))`
* **Memory used**: `1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)`
* **Disk used %**: `(node_filesystem_size_bytes - node_filesystem_free_bytes) / node_filesystem_size_bytes`
* **Any target down**: `up == 0`
* **Postgres down**: `pg_up == 0`
* **Redis up**: `up{job="redis-exporter"}`

---

## Common issues & fixes

* **Targets DOWN** → container not running or not on the same network. Check `docker compose ps` and service names.
* **No Grafana data** → datasource URL must be `http://prometheus:9090` (internal DNS), not `localhost`.
* **High disk growth** → lower retention (e.g., 7–15d) and enable `--storage.tsdb.wal-compression`.
* **Exporter errors** → verify exporter connection creds/env (Postgres/Redis) match your DB containers.
* **Blackbox 500** → confirm module `http_2xx` exists (default) and targets are reachable from inside Docker.

---

## Next steps

* Add more exporters (cadvisor, node exporters on other hosts, etc.).
* Wire **Alertmanager** for email/Slack/Telegram alerts.
* Publish Grafana/Prometheus safely via **Cloudflare Access** (see Hostnames page).

---
*Last updated: Sep 13, 2025*
