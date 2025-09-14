# WAPP_Apache

> Scope: Configure **WAPP (Apache)** to front internal services in **My\_N8N\_Stack**. This page shows: required modules, vhost templates, WebSocket handling, security headers, how to mount configs into the container, and common troubleshooting. **No workflows.**

---

## What WAPP Does

* Provides a single **reverse proxy** entry point for your stack’s UIs.
* Normalizes headers (X‑Forwarded‑For/Proto/Host) so apps (like **n8n**) know they’re behind TLS (Cloudflare) and set cookies correctly.
* Keeps databases/internal APIs **private** (no host port publishing).

> In your compose, **n8n listens on `:6789`** internally. Adjust target ports below if you change them.

---

## Prerequisites

* Your stack is up (`docker compose up -d`).
* The `apache` (WAPP) service is on the same Docker network as the apps it proxies (typically the default network and/or `wappnet`).
* If you use **Cloudflared**, you will usually terminate TLS at Cloudflare and run Apache HTTP‑only on port **80**.

---

## Directory Layout (recommended)

Create a small config bundle you can bind‑mount into the container:

```
./wapp/
  apache2.conf          # optional tweaks; you can use image defaults
  sites/
    n8n.conf
    grafana.conf
    prometheus.conf
    webui.conf
    graphiti.conf
    supabase-kong.conf
  conf.d/
    security-headers.conf
```

In `docker-compose.yml`, mount `./wapp` → `/etc/apache2/` (see snippet below).

---

## Enable Required Modules

WAPP needs at least: `proxy`, `proxy_http`, `headers`, `rewrite`. If you’ll do TLS at Apache, also enable `ssl`.

### Minimal enable script (runs inside the container)

```bash
#a2enmod proxy proxy_http headers rewrite
# optional for TLS at Apache:
#a2enmod ssl
# enable your sites (file names must exist in /etc/apache2/sites-available)
#a2ensite n8n grafana prometheus webui graphiti supabase-kong
# then reload
#apachectl -k graceful
```

> Many Apache images auto‑include `sites-enabled/*.conf`. If yours doesn’t, symlink from `sites-available/`.

---

## Security Headers (shared include)

Put this at `wapp/conf.d/security-headers.conf` and include it from each vhost.

```apache
# wapp/conf.d/security-headers.conf
Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "SAMEORIGIN"
Header always set Referrer-Policy "no-referrer-when-downgrade"
# Add HSTS only if TLS terminates at Apache (not when behind Cloudflared terminating TLS)
#Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
```

---

## VirtualHost Templates (HTTP‑only behind Cloudflared)

If Cloudflared terminates TLS, keep Apache on **:80** and set forwarded headers so apps behave as HTTPS.

### 1) n8n

```apache
# wapp/sites/n8n.conf
<VirtualHost *:80>
  ServerName ${N8N_HOSTNAME}

  ProxyPreserveHost On
  RequestHeader set X-Forwarded-Proto "https"
  RequestHeader set X-Forwarded-For "%{REMOTE_ADDR}s"

  ProxyPass        /  http://n8n:6789/
  ProxyPassReverse /  http://n8n:6789/

  Include /etc/apache2/conf.d/security-headers.conf

  ErrorLog  /var/log/apache2/n8n_error.log
  CustomLog /var/log/apache2/n8n_access.log combined
</VirtualHost>
```

### 2) Grafana

```apache
# wapp/sites/grafana.conf
<VirtualHost *:80>
  ServerName ${GRAFANA_HOSTNAME}

  ProxyPreserveHost On
  RequestHeader set X-Forwarded-Proto "https"
  RequestHeader set X-Forwarded-For "%{REMOTE_ADDR}s"

  ProxyPass        /  http://grafana:3000/
  ProxyPassReverse /  http://grafana:3000/

  Include /etc/apache2/conf.d/security-headers.conf

  ErrorLog  /var/log/apache2/grafana_error.log
  CustomLog /var/log/apache2/grafana_access.log combined
</VirtualHost>
```

### 3) Prometheus

```apache
# wapp/sites/prometheus.conf
<VirtualHost *:80>
  ServerName ${PROMETHEUS_HOSTNAME}

  ProxyPreserveHost On
  RequestHeader set X-Forwarded-Proto "https"
  RequestHeader set X-Forwarded-For "%{REMOTE_ADDR}s"

  ProxyPass        /  http://prometheus:9090/
  ProxyPassReverse /  http://prometheus:9090/

  Include /etc/apache2/conf.d/security-headers.conf

  ErrorLog  /var/log/apache2/prometheus_error.log
  CustomLog /var/log/apache2/prometheus_access.log combined
</VirtualHost>
```

### 4) Open WebUI

```apache
# wapp/sites/webui.conf
<VirtualHost *:80>
  ServerName ${WEBUI_HOSTNAME}

  ProxyPreserveHost On
  RequestHeader set X-Forwarded-Proto "https"
  RequestHeader set X-Forwarded-For "%{REMOTE_ADDR}s"

  # Open WebUI sometimes uses 8080 internally depending on image tag
  ProxyPass        /  http://open-webui:3000/
  ProxyPassReverse /  http://open-webui:3000/

  Include /etc/apache2/conf.d/security-headers.conf

  ErrorLog  /var/log/apache2/webui_error.log
  CustomLog /var/log/apache2/webui_access.log combined
</VirtualHost>
```

### 5) Graphiti

```apache
# wapp/sites/graphiti.conf
<VirtualHost *:80>
  ServerName ${GRAPHITI_HOSTNAME}

  ProxyPreserveHost On
  RequestHeader set X-Forwarded-Proto "https"
  RequestHeader set X-Forwarded-For "%{REMOTE_ADDR}s"

  ProxyPass        /  http://graphiti:8090/
  ProxyPassReverse /  http://graphiti:8090/

  Include /etc/apache2/conf.d/security-headers.conf

  ErrorLog  /var/log/apache2/graphiti_error.log
  CustomLog /var/log/apache2/graphiti_access.log combined
</VirtualHost>
```

### 6) Supabase API (Kong)

```apache
# wapp/sites/supabase-kong.conf
<VirtualHost *:80>
  ServerName ${SUPABASE_HOSTNAME}

  ProxyPreserveHost On
  RequestHeader set X-Forwarded-Proto "https"
  RequestHeader set X-Forwarded-For "%{REMOTE_ADDR}s"

  ProxyPass        /  http://supabase-kong:8000/
  ProxyPassReverse /  http://supabase-kong:8000/

  Include /etc/apache2/conf.d/security-headers.conf

  ErrorLog  /var/log/apache2/supabase_kong_error.log
  CustomLog /var/log/apache2/supabase_kong_access.log combined
</VirtualHost>
```

> **WebSockets/SSE**: If a UI needs explicit WebSocket proxying, add:

```apache
ProxyPass        "/ws"  "ws://n8n:6789/ws"
ProxyPassReverse "/ws"  "ws://n8n:6789/ws"
```

---

## (Optional) TLS Termination at Apache

If you aren’t using Cloudflared for TLS, you can terminate at Apache.

```apache
<VirtualHost *:443>
  ServerName ${GRAFANA_HOSTNAME}

  SSLEngine on
  SSLCertificateFile    /etc/ssl/certs/your.crt
  SSLCertificateKeyFile /etc/ssl/private/your.key
  Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"

  ProxyPreserveHost On
  ProxyPass        /  http://grafana:3000/
  ProxyPassReverse /  http://grafana:3000/

  Include /etc/apache2/conf.d/security-headers.conf
</VirtualHost>
```

When TLS terminates here, remove the `X-Forwarded-Proto https` header or set it conditionally.

---

## Compose Snippet (mounting WAPP configs)

Bind your config bundle into the Apache container and ensure it shares the app network.

```yaml
services:
  apache:
    build: ./apache   # or use an httpd image and copy configs in
    container_name: wapp
    ports:
      - "8085:80"        # dashboard/http entrypoint; Cloudflared will hit :80 inside
      # - "8443:443"     # only if you terminate TLS at Apache
    volumes:
      - ./wapp/sites:/etc/apache2/sites-enabled:ro
      - ./wapp/conf.d:/etc/apache2/conf.d:ro
    depends_on:
      - n8n
      - grafana
      - prometheus
    networks:
      - default
```

> If your base image expects `sites-available` + `sites-enabled`, adjust mounts accordingly (and enable sites with `a2ensite`).

---

## n8n Cookie/Secure Settings

Because TLS terminates at **Cloudflare**, n8n should treat requests as HTTPS even though Apache is speaking HTTP internally. In `.env`:

```ini
N8N_SECURE_COOKIE=false   # TLS ends before n8n; cookies remain valid via X-Forwarded-Proto
WEBHOOK_URL=https://${N8N_HOSTNAME}
```

---

## Logs

* Access logs (per‑vhost): `/var/log/apache2/*_access.log`
* Error logs (per‑vhost): `/var/log/apache2/*_error.log`
* Tail in real time: `docker logs -f wapp`

---

## Troubleshooting

* **403/404 via hostname** → Check that the vhost `ServerName` matches Cloudflare hostname; verify the site is **enabled** and config is mounted.
* **Bad gateway / upstream unreachable** → Ensure the target service is **running** and **on the same Docker network** as `apache`.
* **Mixed content / cookie issues** → Make sure `X-Forwarded-Proto https` is set and `N8N_SECURE_COOKIE=false` when TLS ends at Cloudflare.
* **WebSockets not upgrading** → Add explicit `ProxyPass` for `/ws` to `ws://service:port`.
* **Port conflict on host** → Change the left side of the `ports:` mapping (e.g., `8086:80`).

---
*Last updated: Sep 13, 2025*
