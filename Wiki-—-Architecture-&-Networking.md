# Architecture & Networking

> Scope: Infrastructure only for **My\_N8N\_Stack** (Docker services, networks, hostnames, reverse proxy, tunnels, security). **No workflows.**

---

## Topology (at a glance)

```
[ Browser / CLI ]
      │
      ▼
 ┌──────────┐             Data Layer                 AI Layer                Observability           Access
 │   n8n    │  ──►  Supabase(Postgres) ──►  Ollama (GPU/CPU)          ──►  Prometheus            ─► WAPP (proxy)
 └──────────┘       Qdrant (Vector DB)     Open WebUI / Flowise           Grafana                   Cloudflared (tunnels)
                     Neo4j + Graphiti       (optional UIs)                 Langfuse                 (public hostnames)
                     MinIO (S3 storage)                                    Netdata, Dozzle
                     ClickHouse (analytics)                                 Watchtower
```

**Principles:** local‑first • no SaaS lock‑in • Docker Compose profiles (CPU / NVIDIA / AMD / external Ollama) • least‑exposed by default.

---

## Networks & DNS inside Docker

* All services join a shared user‑defined bridge network (e.g., `stack_net`).
* **Service discovery:** containers can reach each other via **service name** (Docker’s internal DNS), e.g. `http://n8n:5678`, `http://prometheus:9090`.
* You rarely need container IPs; prefer service names.
* External access is handled by **WAPP (proxy)** and optionally **Cloudflared**.

### Example: Compose network section

```yaml
# docker-compose.yml (excerpt)
networks:
  stack_net:
    driver: bridge

services:
  n8n:
    image: n8nio/n8n:latest
    networks:
      - stack_net
    ports:
      - "5678:5678"  # optional if using WAPP/Cloudflared
    # ...

  prometheus:
    image: prom/prometheus:latest
    networks:
      - stack_net
    # ...
```

---

## Hostnames & Ports

* **Internal (Docker):** use service names (`n8n`, `supabase-kong`, `qdrant`, `neo4j`, `graphiti`, `open-webui`, `prometheus`, `grafana`, etc.).
* **Local (host):** default `localhost:PORT` mappings (see \[\[Services Matrix & Ports]]).
* **Public (optional):** `*.yourdomain.com` via **Cloudflared** or your reverse proxy.

> Keep admin UIs (Portainer, Grafana, Prometheus, MinIO Console, Supabase Studio) **private** unless protected behind Cloudflare Access or auth.

---

## Reverse Proxy (WAPP)

**WAPP** fronts services and provides a single place to map public hostnames → internal service names.

### Example config (Caddyfile style, full example)

> Use this if your WAPP uses **Caddy** under the hood. Replace hostnames and emails.

```caddyfile
{
  email admin@yourdomain.com
  # optional: acme_ca https://acme-staging-v02.api.letsencrypt.org/directory
}

# n8n
n8n.yourdomain.com {
  encode zstd gzip
  reverse_proxy n8n:5678
}

# Supabase API (Kong gateway)
supabase.yourdomain.com {
  encode zstd gzip
  reverse_proxy supabase-kong:8000
}

# Open WebUI
webui.yourdomain.com {
  encode zstd gzip
  reverse_proxy open-webui:3000
}

# Grafana
grafana.yourdomain.com {
  encode zstd gzip
  reverse_proxy grafana:3000
}

# Prometheus
prom.yourdomain.com {
  encode zstd gzip
  reverse_proxy prometheus:9090
}

# Neo4j Browser
neo4j.yourdomain.com {
  encode zstd gzip
  reverse_proxy neo4j:7474
}

# Graphiti
graphiti.yourdomain.com {
  encode zstd gzip
  reverse_proxy graphiti:8090
}

# MinIO Console
minio.yourdomain.com {
  encode zstd gzip
  reverse_proxy minio-console:9001
}
```

**Notes**

* If you terminate TLS at **Cloudflared**, you can run Caddy in HTTP‑only mode (or still use TLS for defense‑in‑depth).
* Prefer **service names** (e.g., `grafana:3000`) over `localhost`.

---

## Cloudflared Tunnels (Public Hostnames)

You can publish selected services to the internet without opening inbound ports on your router.

### Steps (high‑level)

1. In the Cloudflare Dashboard → **Zero Trust → Access → Tunnels** → Create **Docker** connector → copy token.
2. Set `CLOUDFLARED_TOKEN` in `.env`.
3. Define public hostnames that point to **internal service names**.

### Example `config.yml` (full example)

```yaml
# cloudflared/config.yml
# Place alongside the container’s mount; adjust paths in compose accordingly.
ingress:
  - hostname: n8n.yourdomain.com
    service: http://n8n:5678
  - hostname: supabase.yourdomain.com
    service: http://supabase-kong:8000
  - hostname: webui.yourdomain.com
    service: http://open-webui:3000
  - hostname: grafana.yourdomain.com
    service: http://grafana:3000
  - hostname: prom.yourdomain.com
    service: http://prometheus:9090
  - hostname: neo4j.yourdomain.com
    service: http://neo4j:7474
  - hostname: graphiti.yourdomain.com
    service: http://graphiti:8090
  - service: http_status:404

# Optional: originRequest and access policies (Zero Trust)
# originRequest:
#   httpHostHeader: n8n.yourdomain.com
```

**Zero Trust (optional but recommended):** protect admin UIs with Cloudflare Access (SSO, policies, IP allowlists).

---

## TLS & Security Model

* **Private by default:** expose only what you must. Keep admin UIs behind Cloudflared Access.
* **Headers:** if using Caddy/WAPP, enable security headers (HSTS, X‑Frame‑Options, CSP tailored to each app).
* **Least privilege:** use strong secrets; avoid reusing credentials across services.
* **Backplane isolation:** only WAPP and Cloudflared need host port mappings.

### Example: Basic security headers (Caddy)

```caddyfile
(generic_security) {
  header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
  header X-Frame-Options "SAMEORIGIN"
  header X-Content-Type-Options "nosniff"
  header Referrer-Policy "no-referrer-when-downgrade"
}

n8n.yourdomain.com {
  import generic_security
  reverse_proxy n8n:5678
}
```

---

## Service Discovery Cheatsheet

* n8n → `http://n8n:5678`
* Supabase (Kong/API) → `http://supabase-kong:8000`
* Supabase Studio → (container name/port as defined in compose)
* Qdrant → `http://qdrant:6333`
* Neo4j → `http://neo4j:7474`
* Graphiti → `http://graphiti:8090`
* Open WebUI → `http://open-webui:3000`
* Prometheus → `http://prometheus:9090`
* Grafana → `http://grafana:3000`
* MinIO API → `http://minio:9000`
* MinIO Console → `http://minio-console:9001`

---

## Common Pitfalls

* **Port collisions:** change host ports in `docker-compose.yml` if something else is bound.
* **DNS confusion:** inside Docker, use **service names**; from your host, use `localhost:PORT` or public hostnames.
* **TLS behind tunnels:** if Cloudflared terminates TLS, don’t double‑TLS unless you know why.
* **Env line endings (Windows):** `.env` must be **LF**, not CRLF.
* **Prometheus targets ‘DOWN’:** verify jobs and container names match; check `http://prometheus:9090/targets`.

---


*Last updated: Sep 13, 2025*
