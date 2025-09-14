# Cloudflare Hostnames: Dashboard Setup (My\_N8N\_Stack)

> This quick guide shows **exactly** how to create public hostnames for your stack and configure the **Cloudflare Dashboard**. It focuses on the **Dashboard method** (no YAML required), with an **optional file-based config** at the end. **No workflows.**

---

## Prereqs

* A domain managed by **Cloudflare DNS** (orange cloud proxy enabled).
* Your stack running with Docker (`docker compose up -d`).
* Your `.env` contains a tunnel token variable used by your compose (**use the one your compose expects**):

  * `CLOUDFLARED_TOKEN=...` **or** `TUNNEL_TOKEN=...`
* All services attached to the same Docker network as `cloudflared` (and `apache`/WAPP if you use it).

> In this stack, **n8n listens on `:6789` internally**. Others: Grafana `:3000`, Prometheus `:9090`, Open WebUI `:3000 or :8080` depending on image, Graphiti `:8090`.

---

## Step 1 — Create a Named Tunnel (Dashboard)

1. Go to **Cloudflare Dashboard** → **Zero Trust**.
2. Navigate to **Networks → Tunnels** (older UI: **Access → Tunnels**).
3. Click **Create a tunnel** → choose **Cloudflared**.
4. Give it a name (e.g., `my-n8n-stack`) → **Save**.
5. Select the **Docker** connector → copy the **Token** (you’ll paste it into `.env`).

Update your `.env`:

```ini
# Use the key your compose expects (pick one)
CLOUDFLARED_TOKEN=PASTE_TUNNEL_TOKEN_HERE
# or
# TUNNEL_TOKEN=PASTE_TUNNEL_TOKEN_HERE
```

Restart just the tunnel:

```bash
docker compose up -d cloudflared
```

> Check logs: `docker logs -f cloudflared` → Wait for **Connected**.

---

## Step 2 — Add Public Hostnames (Dashboard)

For each service you want to expose:

1. Open your tunnel → **Public Hostnames** → **Add a public hostname**.
2. **Hostname**: choose subdomain + your domain, e.g. `n8n.yourdomain.com`.
3. **Service**: select **HTTP** and set the **internal URL** (use Docker **service name** + port):

   * n8n → `http://n8n:6789`
   * Supabase API (Kong) → `http://supabase-kong:8000`
   * Grafana → `http://grafana:3000`
   * Prometheus → `http://prometheus:9090`
   * Open WebUI → `http://open-webui:3000` *(or `:8080` if your image uses it)*
   * Graphiti → `http://graphiti:8090`
4. **Save**. Cloudflare will auto‑create a proxied **CNAME** pointing to the tunnel (no router port‑forward needed).

> Tip: Keep **databases internal‑only** (no hostnames). Publish only UIs you actually use.

---

## Step 3 — Protect Admin UIs (Zero Trust Access)

1. **Zero Trust → Access → Applications → Add an application → Self‑hosted**.
2. **Application name**: e.g., `Grafana`.
3. **Domain**: your hostname (e.g., `grafana.yourdomain.com`).
4. **Session duration**: e.g., `24h`.
5. **Policies → Add a policy**: set **Include** rule (e.g., *Emails ending in* `@yourdomain.com`).
6. **Save**. Repeat for Prometheus, n8n (if exposed), Neo4j Browser, MinIO Console, etc.

Optional hardening:

* Add **2FA**/hardware keys.
* Restrict by **country**, **IP ranges**, or **device posture**.

---

## Step 4 — Verify

* **DNS**: `nslookup n8n.yourdomain.com` should return a **Cloudflare proxied** record.
* **Tunnel**: `docker logs cloudflared | tail -n 50` → look for `Connection established`.
* **Open**: `https://n8n.yourdomain.com` → see the n8n UI (or Access login first if protected).
* **Prometheus targets**: `https://prom.yourdomain.com/targets` (if you exposed it).

If a page 404s, check the tunnel’s **Public Hostnames** list for typos or wrong ports.

---

## Common Gotchas

* **Wrong upstream port** → confirm internal ports from compose (e.g., n8n is **6789** here).
* **Service not on the same network** → attach the service to the same Docker network as `cloudflared`.
* **Wrong token var name** → your compose might expect `TUNNEL_TOKEN`, not `CLOUDFLARED_TOKEN`.
* **Double TLS** → if Apache terminates TLS, keep the Cloudflared upstream as `http://service:port`.
* **WebSockets/SSE** → most UIs work OOTB; if not, proxy `/ws` explicitly in Apache (see WAPP page).

---

## (Optional) File‑Based Config Instead of Dashboard

You can manage routes via a `cloudflared/config.yml` file. Example:

```yaml
# cloudflared/config.yml
ingress:
  - hostname: ${N8N_HOSTNAME}
    service: http://n8n:6789
  - hostname: ${SUPABASE_HOSTNAME}
    service: http://supabase-kong:8000
  - hostname: ${GRAFANA_HOSTNAME}
    service: http://grafana:3000
  - hostname: ${PROMETHEUS_HOSTNAME}
    service: http://prometheus:9090
  - hostname: ${WEBUI_HOSTNAME}
    service: http://open-webui:3000
  - hostname: ${GRAPHITI_HOSTNAME}
    service: http://graphiti:8090
  - service: http_status:404
```

Mount it into the container and keep using your tunnel token.

Compose snippet (adjust to your repo):

```yaml
services:
  cloudflared:
    image: cloudflare/cloudflared:latest
    restart: unless-stopped
    command: tunnel run
    environment:
      # Use the key your compose expects
      - CLOUDFLARED_TOKEN=${CLOUDFLARED_TOKEN}
      # or: - TUNNEL_TOKEN=${TUNNEL_TOKEN}
    volumes:
      - ./cloudflared/config.yml:/etc/cloudflared/config.yml:ro
    networks:
      - default
```

---

## Security Checklist

* ✅ Protect **admin UIs** with Zero Trust Access.
* ✅ Publish only essential UIs; keep DBs internal.
* ✅ Rotate the tunnel token if leaked.
* ✅ Use strong secrets in `.env` (`N8N_ENCRYPTION_KEY`, `JWT_SECRET`, etc.).

---
*Last updated: Sep 13, 2025*
