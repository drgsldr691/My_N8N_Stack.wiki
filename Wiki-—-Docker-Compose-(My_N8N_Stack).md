<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Docker Compose (My_N8N_Stack)</h1>
<blockquote>
<p>Scope: This page documents the <strong>docker-compose</strong> layout for the stack — structure, profiles, networks, volumes, and each service’s role. <strong>No workflows.</strong> Compose is the <strong>source of truth</strong> for ports and exposure.</p>
</blockquote>
<hr>
<h2>File Structure (top-level)</h2>
<ul>
<li>
<p><strong>networks</strong>: <code inline="">gitea</code> (local), <code inline="">wappnet</code> (WAPP/Apache dashboard), <code inline="">default</code> (shared bridge)</p>
</li>
<li>
<p><strong>volumes</strong>: named volumes for persistent data (see list below)</p>
</li>
<li>
<p><strong>x-anchors</strong>: reusable templates</p>
<ul>
<li>
<p><code inline="">x-n8n</code> — common n8n env and labels</p>
</li>
<li>
<p><code inline="">x-ollama</code> — common Ollama runtime settings (KV cache, context length, volume)</p>
</li>
<li>
<p><code inline="">x-init-ollama</code> — model <strong>pre-pull</strong> helper (pulls Qwen + embeddings)</p>
</li>
</ul>
</li>
<li>
<p><strong>services</strong>: containers grouped by purpose (automation, AI, data, observability, access)</p>
</li>
</ul>
<blockquote>
<p><strong>Heads‑up on ports:</strong> In this compose, <strong>n8n exposes <code inline="">6789</code></strong> (not the default 5678). Many UIs are <strong>not</strong> bound to host ports and are intended to be fronted by <strong>WAPP (Apache)</strong> and/or <strong>Cloudflared</strong>. Use this page and <code inline="">docker compose ps</code> to confirm the actual bindings on your machine.</p>
</blockquote>
<hr>
<h2>Networks</h2>
<ul>
<li>
<p><code inline="">default</code> — main bridge for most services (Docker DNS by service name)</p>
</li>
<li>
<p><code inline="">wappnet</code> — attached by <strong>Apache</strong> (WAPP) to front internal services</p>
</li>
<li>
<p><code inline="">gitea</code> — isolated network for a future Gitea setup (currently unused by the core stack)</p>
</li>
</ul>
<hr>
<h2>Volumes</h2>
<p><code inline="">n8n_storage</code>, <code inline="">ollama_storage</code>, <code inline="">qdrant_storage</code>, <code inline="">open-webui</code>, <code inline="">flowise</code>, <code inline="">valkey-data</code>, <code inline="">langfuse_postgres_data</code>, <code inline="">langfuse_clickhouse_data</code>, <code inline="">langfuse_clickhouse_logs</code>, <code inline="">langfuse_minio_data</code>, <code inline="">gitea</code>, <code inline="">netdataconfig</code>, <code inline="">netdatalib</code>, <code inline="">netdatacache</code>, <code inline="">portainer_data</code>, <code inline="">searxng-cache</code>, <code inline="">prometheus-data</code>, <code inline="">grafana-data</code></p>
<blockquote>
<p><strong>Note:</strong> A <code inline="">comfyui_storage</code> volume exists but no ComfyUI service is defined. It’s safe to keep (no effect) or remove from the compose if you prefer a cleaner spec.</p>
</blockquote>
<hr>
<h2>Profiles</h2>
<p>Profiles gate GPU/CPU choices for <strong>Ollama</strong> and the model pre-pull helpers:</p>
<ul>
<li>
<p><code inline="">cpu</code>: <code inline="">ollama-cpu</code>, <code inline="">ollama-pull-llama-cpu</code></p>
</li>
<li>
<p><code inline="">gpu-nvidia</code>: <code inline="">ollama-gpu</code>, <code inline="">ollama-pull-llama-gpu</code></p>
</li>
<li>
<p>(All other services run in all profiles.)</p>
</li>
</ul>
<p><strong>Run examples</strong></p>
<pre><code class="language-bash">python start_services.py --profile cpu
python start_services.py --profile gpu-nvidia
</code></pre>
<hr>
<h2>Service Matrix (from current compose)</h2>

Service | Image/Build | Host Ports | Profile | Notes
-- | -- | -- | -- | --
apache | build:Dockerfile | 8085:80 | all | vols • access
blackbox-exporter | prom/blackbox-exporter:latest | 9115:9115 | all | exporter • observability
clickhouse | clickhouse/clickhouse-server | — | all | vols • expose • data
cloudflared | cloudflare/cloudflared:latest | — | all | access
dozzle | amir20/dozzle:latest | 8180:8080 | all | vols • observability
flowise | flowiseai/flowise | — | all | vols • expose • ai/ui
grafana | grafana/grafana:latest | 3200:3000 | all | vols • observability
graphiti | zepai/graphiti:latest | 8090:8000 | all | depends_on • ai/ui
langfuse-web | langfuse/langfuse:3 | — | all | depends_on • expose • ai/ui
langfuse-worker | langfuse/langfuse-worker:3 | — | all | depends_on • expose • ai/ui
minio | minio/minio | — | all | vols • expose • data
n8n | n8nio/n8n:latest | 6789:6789 | all | depends_on • vols • expose • n8n core
n8n-import | n8nio/n8n:latest | — | all | vols • n8n core
neo4j | neo4j:5.26-enterprise | 7474:7474, 7687:7687 | all | vols • data
netdata | netdata/netdata:stable | 3100:19999 | all | vols • observability
node-exporter | prom/node-exporter:latest | 9100:9100 | all | exporter • observability
ollama-cpu | ollama/ollama:latest | — | cpu | vols • expose • Ollama runtime
ollama-gpu | ollama/ollama:latest | — | gpu-nvidia | vols • expose • Ollama runtime
ollama-pull-llama-cpu | ollama/ollama:latest | — | cpu | depends_on • vols • pre-pull models
ollama-pull-llama-gpu | ollama/ollama:latest | — | gpu-nvidia | depends_on • vols • pre-pull models
open-webui | ghcr.io/open-webui/open-webui:main | — | all | vols • expose • ai/ui
portainer | portainer/portainer-ce:latest | 9101:9000 | all | vols • observability
postgres | postgres:${POSTGRES_VERSION:-latest} | — | all | vols • expose • data
postgres-exporter | prometheuscommunity/postgres-exporter:latest | 9187:9187 | all | vols • exporter • observability
prometheus | prom/prometheus:latest | 9090:9090 | all | vols • observability
qdrant | qdrant/qdrant | — | all | vols • expose • data
redis | docker.io/valkey/valkey:8-alpine | 6380:6379 | all | vols • expose • data
redis-exporter | oliver006/redis_exporter:latest | 9121:9121 | all | exporter • observability
searxng | docker.io/searxng/searxng:latest | — | all | vols • expose
watchtower | containrrr/watchtower:latest | — | all | vols • observability


<blockquote>
<p><strong>Redaction note:</strong> Some services define environment variables directly in compose (e.g., Grafana, Graphiti). In the Wiki we do <strong>not</strong> show actual values. Set real secrets via your <code inline="">.env</code>.</p>
</blockquote>
<hr>
<h2>Key Behaviors &amp; Tips</h2>
<h3>1) n8n bootstrap (import helper)</h3>
<ul>
<li>
<p><code inline="">n8n-import</code> runs once and imports any <code inline="">./n8n/backup/{credentials,workflows}</code> files into the main <code inline="">n8n</code> container.</p>
</li>
<li>
<p>The main <code inline="">n8n</code> declares <code inline="">depends_on: n8n-import</code> with <code inline="">service_completed_successfully</code> to ensure imports happen before startup.</p>
</li>
</ul>
<h3>2) Ollama model pre-pulls</h3>
<ul>
<li>
<p><code inline="">ollama-pull-llama-*</code> containers wait briefly and then <strong>pre-pull</strong>:</p>
<ul>
<li>
<p><code inline="">qwen2.5:7b-instruct-q4_K_M</code></p>
</li>
<li>
<p><code inline="">nomic-embed-text</code></p>
</li>
</ul>
</li>
<li>
<p>This warms the model cache in <code inline="">ollama_storage</code> so first requests are fast.</p>
</li>
</ul>
<h3>3) Observability out-of-the-box</h3>
<ul>
<li>
<p><strong>Prometheus</strong> scrapes exporters: <code inline="">node-exporter</code>, <code inline="">postgres-exporter</code>, <code inline="">redis-exporter</code>, plus <strong>blackbox-exporter</strong> for HTTP checks.</p>
</li>
<li>
<p><strong>Grafana</strong> ships with anonymous view enabled in compose (adjust in <code inline="">.env</code> for production).</p>
</li>
</ul>
<h3>4) Access layer</h3>
<ul>
<li>
<p><strong>Apache (WAPP)</strong> publishes a dashboard on host <code inline="">8085</code> and can proxy internal services by service name.</p>
</li>
<li>
<p><strong>Cloudflared</strong> runs with <code inline="">TUNNEL_TOKEN</code> to expose public hostnames → internal services securely (no router port‑forward).</p>
</li>
</ul>
<h3>5) Data layer</h3>
<ul>
<li>
<p><strong>Postgres</strong>, <strong>Valkey/Redis</strong>, <strong>Qdrant</strong>, <strong>Neo4j</strong>, <strong>ClickHouse</strong>, <strong>MinIO</strong> persist to named volumes.</p>
</li>
<li>
<p>Host ports are deliberately <strong>not</strong> published for most DBs; access them internally by service name.</p>
</li>
</ul>
<hr>
<h2>Customizing Ports (safe patterns)</h2>
<p>Map or change host ports by editing the <strong>left</strong> side of a <code inline="">host:container</code> pair. Example: publish Open WebUI locally.</p>
<pre><code class="language-yaml">services:
  open-webui:
    ports:
      - "3000:8080"   # host:container (compose uses 8080 internally)
</code></pre>
<p>If <strong>n8n 6789</strong> conflicts on your host, remap just the host side:</p>
<pre><code class="language-yaml">services:
  n8n:
    ports:
      - "5678:6789"   # host 5678, container 6789
</code></pre>
<hr>
<h2>Extending with an override file</h2>
<p>Keep <code inline="">docker-compose.yml</code> pristine and add a <code inline="">docker-compose.override.yml</code> for local tweaks:</p>
<pre><code class="language-yaml">services:
  grafana:
    environment:
      GF_SECURITY_ADMIN_USER: ${GF_SECURITY_ADMIN_USER}
      GF_SECURITY_ADMIN_PASSWORD: ${GF_SECURITY_ADMIN_PASSWORD}
    ports:
      - "3001:3000"   # move Grafana to host 3001
</code></pre>
<p>Compose will automatically merge <code inline="">docker-compose.override.yml</code> when you run <code inline="">docker compose up -d</code>.</p>
<hr>
<h2>Health &amp; Validation</h2>
<ul>
<li>
<p>Render compose with env: <code inline="">docker compose config &gt; /dev/null</code></p>
</li>
<li>
<p>Start: <code inline="">docker compose up -d</code> (or via <code inline="">start_services.py --profile &lt;profile&gt;</code>)</p>
</li>
<li>
<p>Check bindings and status: <code inline="">docker compose ps</code></p>
</li>
<li>
<p>Prometheus targets: <code inline="">http://localhost:9090/targets</code></p>
</li>
<li>
<p>Grafana UI (per your mapping): <code inline="">http://localhost:3200</code> (or override)</p>
</li>
<li>
<p>n8n UI: <code inline="">http://localhost:6789</code></p>
</li>
</ul>
<p><em>Last updated: Sep 13, 2025</em></p></body></html><!--EndFragment-->
</body>
</html>