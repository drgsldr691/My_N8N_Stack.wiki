# My_N8N_Stack Wiki — Home

> Scope: This wiki documents the **infrastructure stack** only (Docker services, profiles, env, security, ops). **Workflows are out of scope** here.

---

## What This Stack Is
A self-hosted, local-first automation platform centered on **n8n**, packaged with databases, AI runtimes, observability, and secure access — all orchestrated via **Docker Compose**. It is designed to be private, reproducible, and scalable from a single machine to a small team server.

---

## Requirements
- Docker Desktop / Docker Engine
- Python **3.10+** (for `start_services.py`)
- Git
- A `.env` created from `.env.example` (LF line endings recommended on Windows)

---

## Architecture (at a glance)
[ Browser / CLI ]
│
▼
Data Layer AI Layer Observability Access
│ n8n │ ──► Supabase/Postgres ──► Ollama ──► Prometheus ─► WAPP (proxy)
Qdrant (Vector) Open WebUI/Flowise Grafana Cloudflared (tunnels)
Neo4j + Graphiti (optional UI) Langfuse (optional public)
MinIO (S3) (builders/UI) Netdata/Dozzle/Watchtower
ClickHouse (analytics)

**Principles**
- Local-first, no SaaS lock-in  
- Clear separation of concerns (orchestration, data, AI, observability, access)  
- Profiles for CPU/GPU and “bring your own Ollama” setups

---

## Service Overview

| Service            | Purpose                                   | Default Local URL            | Notes |
|--------------------|--------------------------------------------|------------------------------|-------|
| **n8n**            | Automation/orchestration engine            | `http://localhost:5678`      | Core UI/API |
| **Supabase (PG)**  | Postgres DB + REST/auth tooling            | `http://localhost:54323`     | Studio UI; Postgres under the hood |
| **Qdrant**         | Vector DB for embeddings/RAG               | `http://localhost:6333`      | HTTP API |
| **Neo4j**          | Graph database                             | `http://localhost:7474`      | Browser |
| **Graphiti**       | Graph visualization for Neo4j              | `http://localhost:8090`      | UI |
| **MinIO API**      | S3-compatible object storage (API)         | `http://localhost:9000`      | S3 endpoint |
| **MinIO Console**  | MinIO management UI                        | `http://localhost:9001`      | Web console |
| **ClickHouse**     | Fast analytics/telemetry                   | (as configured)              | Used by some observability flows |
| **Ollama**         | Local LLM runtime                          | (container endpoint)         | GPU/CPU depending on profile |
| **Open WebUI**     | Chat UI for local models                   | `http://localhost:3000`      | Optional UI |
| **Flowise**        | Visual AI pipeline builder                 | (as configured)              | Optional builder |
| **Prometheus**     | Metrics store                              | `http://localhost:9090`      | Targets page for status |
| **Grafana**        | Dashboards                                 | `http://localhost:3001`*     | *Verify port in compose |
| **Langfuse**       | LLM observability/tracing                  | `http://localhost:3030`      | UI for traces |
| **Portainer**      | Container management                       | `http://localhost:9101`      | Optional |
| **Netdata**        | Host metrics                               | `http://localhost:3100`      | Realtime |
| **Dozzle**         | Live container logs                        | `http://localhost:8888`      | Tail logs in browser |
| **Watchtower**     | Auto image updates                         | (daemon)                     | Optional |
| **SearXNG**        | Private metasearch                         | `http://localhost:8080`      | Optional |
| **WAPP**           | Web/proxy pack tuned for n8n               | (as configured)              | Fronts services |
| **Cloudflared**    | Secure tunnels for public hostnames        | (daemon)                     | Optional external access |

> **Note:** ComfyUI is intentionally omitted in this stack until production-ready.

---

## Profiles
Choose one at start time:

- `cpu` — Run everything on CPU (Ollama uses CPU).
- `gpu-nvidia` — Enable NVIDIA GPU acceleration for Ollama.
- `gpu-amd` — Enable AMD GPU (Linux-only).
- `none` — Externalize Ollama (use a host/remote instance instead of containerized Ollama).

Example:

# NVIDIA GPU
python start_services.py --profile gpu-nvidia

# AMD GPU (Linux)
python start_services.py --profile gpu-amd

# CPU only
python start_services.py --profile cpu

# Bring-your-own Ollama
python start_services.py --profile none
Environment & Configuration
Create and fill a .env (from .env.example). Keep it out of source control.

Common keys

# Cloudflare (optional)
CLOUDFLARED_TOKEN=your-token-here

# Public hostnames (optional; used by WAPP/Cloudflare)
N8N_HOSTNAME=n8n.yourdomain.com
SUPABASE_HOSTNAME=supabase.yourdomain.com
WEBUI_HOSTNAME=webui.yourdomain.com
LANGFUSE_HOSTNAME=langfuse.yourdomain.com
GRAPHITI_HOSTNAME=graphiti.yourdomain.com
GRAFANA_HOSTNAME=grafana.yourdomain.com
PROMETHEUS_HOSTNAME=prometheus.yourdomain.com

# Database / auth
POSTGRES_PASSWORD=strong-change-me
JWT_SECRET=very-long-random-string
SUPABASE_ANON_KEY=change-me
SUPABASE_SERVICE_ROLE_KEY=change-me
Windows note: Ensure .env uses LF line endings (CRLF can break services).

Start / Stop / Upgrade
Start

python start_services.py --profile cpu   # or gpu-nvidia / gpu-amd / none
Stop

python start_services.py --down
Upgrade

# adjust profile flag to match how you run the stack
docker compose -p localai -f docker-compose.yml --profile cpu down
docker compose -p localai -f docker-compose.yml --profile cpu pull
python start_services.py --profile cpu
Secure Remote Access (Cloudflared)
You can publish select services via Cloudflare Tunnels without exposing your host directly.

High-level:

In Cloudflare Dashboard → Zero Trust → Access → Tunnels → Create Docker connector → copy token.

Set CLOUDFLARED_TOKEN in .env.

Add public hostnames (examples):

n8n → http://n8n:5678

Supabase → http://supabase-kong:8000

Grafana → http://grafana:3000

Prometheus → http://prometheus:9090

Start the stack with your chosen profile.

Monitoring & Observability
Prometheus as the source of truth for metrics (/targets page for health).

Grafana for dashboards (point datasource to http://prometheus:9090).

Netdata for host-level realtime stats.

Dozzle for live logs.

Langfuse (optional) for tracing LLM calls.

Security & Hardening
Keep .env private; rotate tokens regularly.

Expose admin UIs only behind Cloudflared or a VPN; restrict by IP where possible.

Use strong POSTGRES_PASSWORD, JWT_SECRET, and Supabase keys.

Back up Postgres and MinIO regularly; test restores.

Troubleshooting (Quick Hits)
.env on Windows → switch to LF line endings in VS Code.

Supabase pooler restarts → ensure sane pool size; verify passwords (avoid special chars like @ if issues).

SearXNG restarts → chmod 755 searxng.

No GPU → confirm Docker’s GPU runtime and drivers; use correct profile.

Empty dashboards → check Prometheus Targets page (services must be UP).