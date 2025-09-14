<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Services Matrix &amp; Ports</h1>
<blockquote>
<p>Scope: <strong>Stack infrastructure only</strong> (containers, ports, endpoints). <strong>No workflows.</strong></p>
</blockquote>
<p>This page lists each service in <strong>My_N8N_Stack</strong>, its Docker service name, internal URL (inside the Docker network), the typical local <strong>host</strong> port mapping (from the default compose), and practical notes for health checks and exposure. Always treat your <code inline="">docker-compose.yml</code> as the source of truth for final port numbers.</p>
<hr>
<h2>Quick Matrix</h2>

Service | Docker Service Name | Internal URL (Docker DNS) | Default Host Port* | Admin UI / Path | Notes
-- | -- | -- | -- | -- | --
n8n | n8n | http://n8n:5678 | 5678 | / | Orchestrator; consider reverse proxying via WAPP/Cloudflared.
Supabase Studio | supabase-studio | http://supabase-studio:3000 | 54323 | / | UI for Postgres via Supabase; Postgres itself is internal-only.
Supabase API (Kong) | supabase-kong | http://supabase-kong:8000 | internal | / | Expose via WAPP/Cloudflared rather than mapping a host port.
Postgres (DB) | supabase-db | postgres://supabase-db:5432 | internal | – | Access from host only if you deliberately publish 5432.
Qdrant | qdrant | http://qdrant:6333 | 6333 | / | Vector DB; optional public exposure.
Neo4j (HTTP) | neo4j | http://neo4j:7474 | 7474 | / | Neo4j Browser; Bolt is 7687 (internal unless published).
Graphiti | graphiti | http://graphiti:8090 | 8090 | / | Visualization for Neo4j.
MinIO API | minio | http://minio:9000 | 9000 | / | S3-compatible API.
MinIO Console | minio-console | http://minio-console:9001 | 9001 | / | Web console.
ClickHouse | clickhouse | http://clickhouse:8123 | (varies) | / | HTTP 8123; native 9000/9440; verify compose.
Ollama | ollama | http://ollama:11434 | (profile) | / | Local LLM runtime; GPU/CPU based on profile.
Open WebUI | open-webui | http://open-webui:3000 | 3000 | / | Chat UI for local models.
Flowise | flowise | http://flowise:3002 | (varies) | / | Visual AI pipeline builder (optional).
Prometheus | prometheus | http://prometheus:9090 | 9090 | /, /targets | Metrics store & UI.
Grafana | grafana | http://grafana:3000 | 3001† | / | Some setups use 3001 on host; confirm compose.
Langfuse | langfuse-web | http://langfuse-web:3030 | 3030 | / | LLM observability UI.
Portainer | portainer | http://portainer:9000 | 9101 | / | Host port often remapped to 9101.
Netdata | netdata | http://netdata:19999 | 3100 | / | Host port often remapped to 3100.
Dozzle | dozzle | http://dozzle:8080 | 8888 | / | Live container logs (host remap typical).
SearXNG | searxng | http://searxng:8080 | 8080 | / | Private meta‑search engine.
WAPP (proxy) | wapp | http://wapp:80 | (as configured) | / | Reverse proxy / landing; fronts services.
Cloudflared | cloudflared | – | – | – | Tunnels public hostnames → internal services.


<blockquote>
<p>Keep admin UIs behind Cloudflare Access or restrict by IP. Avoid direct, unauthenticated exposure.</p>
</blockquote>
<hr>
<h2>Overriding Ports Safely</h2>
<p><strong>Change host port mappings</strong> (left side) in <code inline="">docker-compose.yml</code>:</p>
<pre><code class="language-yaml">services:
  grafana:
    ports:
      - "3002:3000"  # host:container → host now 3002
</code></pre>
<p><strong>Avoid collisions</strong> with other local apps:</p>
<ul>
<li>
<p>Common conflicts: <code inline="">3000</code> (React dev servers &amp; Grafana), <code inline="">8080</code> (Dozzle/SearXNG), <code inline="">5432</code> (local Postgres), <code inline="">80/443</code> (IIS/Apache), <code inline="">9100+</code> (exporters).</p>
</li>
</ul>
<p><strong>Discover ports in use</strong></p>
<ul>
<li>
<p>Linux/macOS: <code inline="">lsof -i :3000</code> or <code inline="">ss -ltnp | grep :3000</code></p>
</li>
<li>
<p>Windows (PowerShell): <code inline="">netstat -ano | findstr :3000</code></p>
</li>
</ul>
<hr>
<h2>Health &amp; Readiness Hints (Generic)</h2>
<p>These endpoints vary by version; use them as starting points and validate against your compose images:</p>
<ul>
<li>
<p><strong>Prometheus:</strong> <code inline="">/-/ready</code>, <code inline="">/targets</code></p>
</li>
<li>
<p><strong>Grafana:</strong> <code inline="">/api/health</code></p>
</li>
<li>
<p><strong>MinIO API:</strong> <code inline="">/minio/health/live</code></p>
</li>
<li>
<p><strong>Neo4j:</strong> HTTP 200 on <code inline="">/</code> (Browser) and Bolt on <code inline="">:7687</code></p>
</li>
<li>
<p><strong>n8n:</strong> HTTP 200 on <code inline="">/</code> (basic check); consult docs for</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>