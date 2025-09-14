<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Environment Variables (Deep Dive) (My_N8N_Stack)</h1>
<blockquote>
<p>Scope: Infrastructure <strong>env configuration</strong> for <strong>My_N8N_Stack</strong>. This page explains required vs optional variables, safe defaults, validation steps, and common pitfalls. <strong>No workflows.</strong></p>
</blockquote>
<hr>
<h2>Philosophy &amp; Conventions</h2>
<ul>
<li>
<p><strong>Single source of truth:</strong> All runtime secrets and toggles live in <code inline="">.env</code> (created from <code inline="">.env.example</code>).</p>
</li>
<li>
<p><strong>Do not commit</strong> secrets. <code inline="">.gitignore</code> excludes <code inline="">.env</code> by default.</p>
</li>
<li>
<p><strong>UPPER_SNAKE_CASE</strong> keys; minimal quoting; avoid trailing spaces.</p>
</li>
<li>
<p>Use <strong>LF</strong> line endings (especially on Windows).</p>
</li>
</ul>
<hr>
<h2>Required vs Optional (At a Glance)</h2>

Area | Key(s) | Required | Notes
-- | -- | -- | --
Database/Auth | POSTGRES_PASSWORD, JWT_SECRET | ✅ | Strong values; rotate if leaked.
Supabase | ANON_KEY, SERVICE_ROLE_KEY | ✅ | Upstream naming (equivalent in purpose to SUPABASE_ANON_KEY / SUPABASE_SERVICE_ROLE_KEY).
n8n | N8N_ENCRYPTION_KEY, N8N_USER_MANAGEMENT_JWT_SECRET | ✅ | Encryption and user mgmt secrets.
Cloudflared | CLOUDFLARED_TOKEN | ⭕ | Only if tunnels are enabled.
Public Hostnames | N8N_HOSTNAME, SUPABASE_HOSTNAME, WEBUI_HOSTNAME, GRAFANA_HOSTNAME, PROMETHEUS_HOSTNAME, GRAPHITI_HOSTNAME | ⭕ | Required only if publishing via WAPP/Cloudflared.
Ollama (external) | OLLAMA_HOST | ⭕ | Required in none profile (bring-your-own Ollama).
MinIO | MINIO_ROOT_PASSWORD | ⭕ | Set if exposing console/API.
Grafana | GF_SECURITY_ADMIN_USER, GF_SECURITY_ADMIN_PASSWORD | ⭕ | Avoid defaults on first run.
Langfuse/ClickHouse | LANGFUSE_*, CLICKHOUSE_PASSWORD | ⭕ | Only if enabling Langfuse.


<hr>
<h2>Compatibility note (Supabase keys)</h2>
<p>Your stack uses <strong><code inline="">ANON_KEY</code></strong> and <strong><code inline="">SERVICE_ROLE_KEY</code></strong> (Supabase upstream naming).<br>
Some guides use <code inline="">SUPABASE_ANON_KEY</code> / <code inline="">SUPABASE_SERVICE_ROLE_KEY</code> — they serve the same purpose. If you switch naming later, ensure your compose/services reference the same keys.</p>
<hr>
<h2>Validation Checklist</h2>
<ol>
<li>
<p><strong>Line endings</strong> (Windows): Switch <code inline="">.env</code> to <strong>LF</strong> in VS Code.</p>
</li>
<li>
<p><strong>Render compose with env</strong>:</p>
<pre><code class="language-bash">docker compose config &gt; /dev/null
</code></pre>
</li>
<li>
<p><strong>Smoke test containers</strong>:</p>
<pre><code class="language-bash">docker compose up -d &amp;&amp; docker compose ps
</code></pre>
</li>
<li>
<p><strong>Health checks</strong>:</p>
<ul>
<li>
<p>Prometheus targets → <code inline="">http://localhost:9090/targets</code></p>
</li>
<li>
<p>Grafana health → <code inline="">http://localhost:3001/api/health</code> (or mapped port)</p>
</li>
<li>
<p>MinIO live → <code inline="">http://localhost:9000/minio/health/live</code></p>
</li>
<li>
<p>n8n UI → <code inline="">http://localhost:5678</code></p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>Common Pitfalls &amp; Fixes</h2>
<ul>
<li>
<p><strong>CRLF breaks containers (Windows)</strong> → change to <strong>LF</strong>.</p>
</li>
<li>
<p><strong>Special characters</strong> in some passwords (e.g., <code inline="">@</code>) can break images → prefer long alphanumerics or escape properly.</p>
</li>
<li>
<p><strong>Trailing spaces</strong> become part of the value → avoid.</p>
</li>
<li>
<p><strong>Stale env</strong> after edits → recreate containers: <code inline="">docker compose up -d --force-recreate</code>.</p>
</li>
<li>
<p><strong>Port collisions</strong> → edit <code inline="">ports:</code> mappings or stop the conflicting app.</p>
</li>
</ul>
<hr>
<h2>Complete <code inline="">.env.example</code> (copy/paste)</h2>
<blockquote>
<p>Copy to <code inline="">.env</code>, then replace every <code inline="">CHANGE_ME...</code> with real values.</p>
</blockquote>
<pre><code class="language-ini">#######################################################################
# n8n configuration
#######################################################################

# 64-byte hex recommended; keep private
N8N_ENCRYPTION_KEY=CHANGE_ME_64_HEX
# Long random string for user management JWT
N8N_USER_MANAGEMENT_JWT_SECRET=CHANGE_ME_LONG_RANDOM

# The hostname used for n8n (Cloudflare tunnel + WEBHOOK_URL)
N8N_HOSTNAME=n8n.example.com
N8N_PROTOCOL=https
WEBHOOK_URL=https://n8n.example.com

# n8n’s internal container port
N8N_PORT=5678
# Set false if TLS terminates at proxy/tunnel (e.g., Cloudflared/Caddy)
N8N_SECURE_COOKIE=false


#######################################################################
# Supabase configuration
#######################################################################

POSTGRES_PASSWORD=CHANGE_ME_STRONG_DB_PASSWORD
JWT_SECRET=CHANGE_ME_LONG_RANDOM
ANON_KEY=CHANGE_ME_SUPABASE_ANON_KEY
SERVICE_ROLE_KEY=CHANGE_ME_SUPABASE_SERVICE_ROLE_KEY
DASHBOARD_USERNAME=supabase
DASHBOARD_PASSWORD=CHANGE_ME_DASHBOARD_PASSWORD
POOLER_TENANT_ID=1000


#######################################################################
# Neo4j configuration
#######################################################################

# Format: username/password
NEO4J_AUTH=neo4j/CHANGE_ME_NEO4J_PASSWORD
NEO4J_USER=neo4j
NEO4J_PASSWORD=CHANGE_ME_NEO4J_PASSWORD


#######################################################################
# Langfuse / Observability (and related services)
#######################################################################

CLICKHOUSE_PASSWORD=CHANGE_ME_CLICKHOUSE_PASSWORD
MINIO_ROOT_PASSWORD=CHANGE_ME_MINIO_ROOT_PASSWORD
LANGFUSE_SALT=CHANGE_ME_LONG_RANDOM
NEXTAUTH_SECRET=CHANGE_ME_LONG_RANDOM
ENCRYPTION_KEY=CHANGE_ME_64_HEX
# Note: Host name may be 'postgres' or 'db' depending on your compose file
DATABASE_URL=postgresql://postgres:${POSTGRES_PASSWORD}@postgres:5432/postgres
CLICKHOUSE_URL=http://clickhouse:${CLICKHOUSE_PASSWORD}@clickhouse:8123/default
CLICKHOUSE_MIGRATION_URL=clickhouse://${CLICKHOUSE_PASSWORD}@clickhouse:9000/default

#######################################################################
# Database defaults
#######################################################################

POSTGRES_HOST=db
POSTGRES_DB=postgres
POSTGRES_PORT=5432
POSTGRES_USER=postgres


#######################################################################
# Supavisor / connection pooler
#######################################################################

POOLER_PROXY_PORT_TRANSACTION=6543
POOLER_DEFAULT_POOL_SIZE=20
POOLER_MAX_CLIENT_CONN=100
SECRET_KEY_BASE=CHANGE_ME_LONG_RANDOM
# Must be exactly 32 characters
VAULT_ENC_KEY=CHANGE_ME_32_CHAR_ENC_KEY________________
POOLER_DB_POOL_SIZE=5


#######################################################################
# Misc API ports (internal defaults)
#######################################################################

KONG_HTTP_PORT=8000
KONG_HTTPS_PORT=8443
PGRST_DB_SCHEMAS=public,storage,graphql_public


#######################################################################
# Flowise auth
#######################################################################

FLOWISE_USERNAME=you@example.com
FLOWISE_PASSWORD=CHANGE_ME_FLOWISE_PASSWORD


#######################################################################
# GoTrue auth service (Supabase)
#######################################################################

SITE_URL=http://localhost:3000
ADDITIONAL_REDIRECT_URLS=
JWT_EXPIRY=3600
DISABLE_SIGNUP=false
API_EXTERNAL_URL=http://localhost:8000

MAILER_URLPATHS_CONFIRMATION="/auth/v1/verify"
MAILER_URLPATHS_INVITE="/auth/v1/verify"
MAILER_URLPATHS_RECOVERY="/auth/v1/verify"
MAILER_URLPATHS_EMAIL_CHANGE="/auth/v1/verify"

ENABLE_EMAIL_SIGNUP=true
ENABLE_EMAIL_AUTOCONFIRM=true
SMTP_ADMIN_EMAIL=admin@example.com
SMTP_HOST=supabase-mail
SMTP_PORT=2500
SMTP_USER=fake_mail_user
SMTP_PASS=fake_mail_password
SMTP_SENDER_NAME=fake_sender
ENABLE_ANONYMOUS_USERS=false
ENABLE_PHONE_SIGNUP=true
ENABLE_PHONE_AUTOCONFIRM=true


#######################################################################
# Studio (Supabase dashboard)
#######################################################################

STUDIO_DEFAULT_ORGANIZATION=Default Organization
STUDIO_DEFAULT_PROJECT=Default Project
STUDIO_PORT=3000
SUPABASE_PUBLIC_URL=http://localhost:8000
IMGPROXY_ENABLE_WEBP_DETECTION=true

# Global LLM / OpenAI compatibility (used by Graphiti and others)
OPENAI_API_KEY=CHANGE_ME_OPENAI_KEY_OR_LEAVE_EMPTY


#######################################################################
# Functions &amp; Logs
#######################################################################

FUNCTIONS_VERIFY_JWT=false
LOGFLARE_PUBLIC_ACCESS_TOKEN=CHANGE_ME_LOGFLARE_PUBLIC
LOGFLARE_PRIVATE_ACCESS_TOKEN=CHANGE_ME_LOGFLARE_PRIVATE
DOCKER_SOCKET_LOCATION=/var/run/docker.sock
GOOGLE_PROJECT_ID=CHANGE_ME_GOOGLE_PROJECT_ID
GOOGLE_PROJECT_NUMBER=CHANGE_ME_GOOGLE_PROJECT_NUMBER


#######################################################################
# Graphiti configuration
#######################################################################

# Uses OPENAI_API_KEY defined above, or provide a tool-compatible endpoint
OPENAI_BASE_URL=http://ollama:11434/v1
OPENAI_MODEL=qwen2.5:14b-instruct
OPENAI_SMALL_MODEL=llama3.2:3b
OPENAI_EMBEDDING_MODEL=nomic-embed-text:latest

GRAPHITI_HOSTNAME=graphiti.example.com


#######################################################################
# Cloudflared configuration
#######################################################################

CLOUDFLARED_TOKEN=CHANGE_ME_CLOUDFLARE_TUNNEL_TOKEN


#######################################################################
# ComfyUI configuration
#######################################################################
# Intentionally omitted in this release. Add back only if you enable ComfyUI.
# (HF_API_TOKEN, CIVITAI_API_TOKEN, etc.)
</code></pre>
<hr>
<p><em>Last updated: Sep 13, 2025</em></p></body></html><!--EndFragment-->
</body>
</html>