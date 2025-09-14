<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Operations: Backups &amp; Restore (My_N8N_Stack)</h1>
<blockquote>
<p>Scope: <strong>Infrastructure-only</strong> backups &amp; restores for this stack (containers, volumes, and service data). No workflow docs. Commands assume GNU/Linux or macOS shell and <code inline="">docker compose</code> (v2). Adjust paths for Windows/WSL.</p>
</blockquote>
<hr>
<h2>What to Back Up (at minimum)</h2>

Layer | What | Why | How (quick)
-- | -- | -- | --
Postgres (Supabase) | Database schema & data | Core state | pg_dump logical dumps (online) + optional volume snapshot
MinIO (S3) | Buckets/objects | File payloads | mc mirror or volume snapshot
Qdrant | Collections & points | RAG embeddings | API snapshots (online) or volume snapshot
Neo4j | Graph store | Graph knowledge | Volume snapshot (simple) or neo4j-admin dump
ClickHouse | Tables | Analytics | Volume snapshot (simple) or BACKUP SQL (if configured)
Prometheus | Time-series TSDB | Metrics history | TSDB snapshot API or volume snapshot
Grafana | Dashboards & config | Observability | Export JSON + volume snapshot
n8n app data | Credentials, executions, settings | Orchestrator state | Volume snapshot (n8n_storage)
Open WebUI / Flowise | App configs | Convenience | Volume snapshot
Portainer/Netdata/Dozzle | Config/state | Admin UIs | Volume snapshot


<blockquote>
<p><strong>Source of truth:</strong> Your <code inline="">docker-compose.yml</code> defines the actual <strong>service names</strong> and <strong>volume names</strong>. From your current compose, notable volumes include: <code inline="">n8n_storage</code>, <code inline="">ollama_storage</code>, <code inline="">qdrant_storage</code>, <code inline="">open-webui</code>, <code inline="">flowise</code>, <code inline="">valkey-data</code>, <code inline="">langfuse_postgres_data</code>, <code inline="">langfuse_clickhouse_data</code>, <code inline="">langfuse_clickhouse_logs</code>, <code inline="">langfuse_minio_data</code>, <code inline="">gitea</code>, <code inline="">netdataconfig</code>, <code inline="">netdatalib</code>, <code inline="">netdatacache</code>, <code inline="">portainer_data</code>, <code inline="">searxng-cache</code>, <code inline="">prometheus-data</code>, <code inline="">grafana-data</code>.</p>
</blockquote>
<hr>
<h2>Conventions</h2>
<ul>
<li>
<p>Create a local folder for artifacts:</p>
<pre><code class="language-bash">mkdir -p backups/{postgres,minio,qdrant,neo4j,clickhouse,prometheus,grafana,n8n,open-webui,flowise,volumes}
</code></pre>
</li>
<li>
<p>Run commands from your repo root (where <code inline="">docker-compose.yml</code> lives).</p>
</li>
<li>
<p>Use <code inline="">-T</code> with <code inline="">docker compose exec</code> to disable TTY when piping.</p>
</li>
</ul>
<hr>
<h2>Postgres (Supabase bundle)</h2>
<h3>Backup — logical dump (online, recommended)</h3>
<pre><code class="language-bash"># Single database (postgres) in custom format (.dump)
docker compose exec -T postgres pg_dump \
  -U postgres -d postgres -Fc \
  &gt; backups/postgres/postgres_$(date +%F).dump

# All DBs and roles (bigger; optional)
docker compose exec -T postgres pg_dumpall \
  -U postgres --globals-only \
  &gt; backups/postgres/globals_$(date +%F).sql
</code></pre>
<h3>Restore</h3>
<pre><code class="language-bash"># Restore single DB dump into a clean database named postgres
cat backups/postgres/postgres_YYYY-MM-DD.dump | \
  docker compose exec -T postgres pg_restore -U postgres -d postgres --clean --if-exists

# Restore globals (roles, etc.) if you dumped them
cat backups/postgres/globals_YYYY-MM-DD.sql | \
  docker compose exec -T postgres psql -U postgres
</code></pre>
<blockquote>
<p>Ensure <code inline="">POSTGRES_PASSWORD</code> in <code inline="">.env</code> matches the running container’s auth.</p>
</blockquote>
<hr>
<h2>MinIO (S3)</h2>
<h3>Backup — mirror with <code inline="">mc</code> (online)</h3>
<pre><code class="language-bash"># Configure a temporary mc client container to talk to minio service
alias dkr='docker run --rm --network $(docker network ls --format "{{.Name}}" | grep _default) -v "$PWD/backups/minio:/backups" minio/mc'

dkr alias set local http://minio:9000 $MINIO_ROOT_USER $MINIO_ROOT_PASSWORD
# Mirror all buckets
dkr mirror --overwrite --remove local /backups/mirror
</code></pre>
<h3>Restore</h3>
<pre><code class="language-bash">dkr mirror --overwrite /backups/mirror local
</code></pre>
<blockquote>
<p>Alternatively: snapshot the <code inline="">langfuse_minio_data</code> (and any other MinIO data volumes) via volume tar (see <strong>Volume Snapshots</strong> below).</p>
</blockquote>
<hr>
<h2>Qdrant</h2>
<h3>Backup — API snapshot (online)</h3>
<pre><code class="language-bash"># Create a snapshot for a collection
COL=my_collection
curl -sX POST http://localhost:6333/collections/$COL/snapshots | jq
# List snapshots
curl -s http://localhost:6333/collections/$COL/snapshots | jq
# Download a snapshot file
SNAP=SNAPSHOT_FILE_NAME
curl -o backups/qdrant/${COL}_${SNAP} http://localhost:6333/collections/$COL/snapshots/$SNAP
</code></pre>
<h3>Restore — from snapshot (offline preferred)</h3>
<ol>
<li>
<p>Stop qdrant: <code inline="">docker compose stop qdrant</code></p>
</li>
<li>
<p>Place snapshot file into the qdrant snapshots dir inside the volume (path depends on image; simplest is to <strong>replace the entire volume</strong> from a backup tar).</p>
</li>
<li>
<p>Start qdrant: <code inline="">docker compose start qdrant</code></p>
</li>
</ol>
<blockquote>
<p>Simpler (and common for small/med setups): use <strong>Volume Snapshots</strong> for <code inline="">qdrant_storage</code>.</p>
</blockquote>
<hr>
<h2>Neo4j (Enterprise 5.x image in your compose)</h2>
<h3>Backup — simple volume snapshot (works universally)</h3>
<pre><code class="language-bash"># Stop to ensure a consistent copy
docker compose stop neo4j
# Snapshot the volume by tarring the data directory via a helper container
docker run --rm -v neo4j:/data -v "$PWD/backups/neo4j:/backup" alpine \
  sh -c "cd / &amp;&amp; tar czf /backup/neo4j_data_$(date +%F).tar.gz data"
# Restart
docker compose start neo4j
</code></pre>
<h3>(Advanced) Online dump (enterprise)</h3>
<p>If you have the backup service configured, you can run <code inline="">neo4j-admin database backup</code>. Otherwise, prefer the stop‑and‑snapshot approach above.</p>
<h3>Restore</h3>
<pre><code class="language-bash">docker compose stop neo4j
rm -rf /var/lib/docker/volumes/neo4j/_data/*  # adjust if not Docker Desktop
# Unpack your snapshot back into the volume
docker run --rm -v neo4j:/data -v "$PWD/backups/neo4j:/backup" alpine \
  sh -c "cd / &amp;&amp; tar xzf /backup/neo4j_data_YYYY-MM-DD.tar.gz"
docker compose start neo4j
</code></pre>
<hr>
<h2>ClickHouse</h2>
<h3>Backup — simplest (volume snapshot)</h3>
<pre><code class="language-bash">docker compose stop clickhouse
docker run --rm -v clickhouse:/var/lib/clickhouse -v "$PWD/backups/clickhouse:/backup" alpine \
  sh -c "cd / &amp;&amp; tar czf /backup/clickhouse_data_$(date +%F).tar.gz var/lib/clickhouse"
docker compose start clickhouse
</code></pre>
<h3>(Optional) SQL backup</h3>
<p>If you maintain a <code inline="">Disk('backups')</code> in ClickHouse, you can:</p>
<pre><code class="language-bash">docker compose exec -T clickhouse clickhouse-client --multiquery &lt;&lt;'SQL'
BACKUP DATABASE default TO Disk('backups', 'bk_$(date +%Y%m%d)');
SQL
</code></pre>
<h3>Restore</h3>
<p>Reverse the snapshot, or use <code inline="">RESTORE</code> if using SQL backups.</p>
<hr>
<h2>Prometheus TSDB</h2>
<h3>Backup — online snapshot API</h3>
<pre><code class="language-bash"># Create TSDB snapshot
echo "Creating snapshot..." &amp;&amp; \
  curl -s -XPOST http://localhost:9090/api/v1/admin/tsdb/snapshot?skip_head=false | jq
# Snapshot will appear under Prometheus data dir (volume: prometheus-data)
</code></pre>
<h3>Restore</h3>
<p>Stop Prometheus and replace the data directory (or load the snapshot back into <code inline="">data/</code>), then start.</p>
<hr>
<h2>Grafana</h2>
<h3>Backup</h3>
<ul>
<li>
<p>Export dashboards as JSON (UI or API), and</p>
</li>
<li>
<p>Snapshot the <code inline="">grafana-data</code> volume:</p>
</li>
</ul>
<pre><code class="language-bash">docker compose stop grafana
docker run --rm -v grafana-data:/var/lib/grafana -v "$PWD/backups/grafana:/backup" alpine \
  sh -c "cd / &amp;&amp; tar czf /backup/grafana_data_$(date +%F).tar.gz var/lib/grafana"
docker compose start grafana
</code></pre>
<h3>Restore</h3>
<p>Unpack the tar into <code inline="">grafana-data</code>, then restart.</p>
<hr>
<h2>n8n / Open WebUI / Flowise (app state)</h2>
<h3>Backup — volumes</h3>
<pre><code class="language-bash"># n8n
docker run --rm -v n8n_storage:/data -v "$PWD/backups/n8n:/backup" alpine \
  sh -c "cd / &amp;&amp; tar czf /backup/n8n_$(date +%F).tar.gz data"
# Open WebUI
docker run --rm -v open-webui:/data -v "$PWD/backups/open-webui:/backup" alpine \
  sh -c "cd / &amp;&amp; tar czf /backup/openwebui_$(date +%F).tar.gz data"
# Flowise
docker run --rm -v flowise:/data -v "$PWD/backups/flowise:/backup" alpine \
  sh -c "cd / &amp;&amp; tar czf /backup/flowise_$(date +%F).tar.gz data"
</code></pre>
<h3>Restore</h3>
<p>Reverse the tar into the volume with the same pattern, then restart containers.</p>
<hr>
<h2>Volume Snapshots — Generic Helper</h2>
<p>When in doubt, snapshot the <strong>named Docker volume</strong> directly.</p>
<h3>Backup any named volume</h3>
<pre><code class="language-bash">VOL=n8n_storage   # change me
docker run --rm -v ${VOL}:/vol -v "$PWD/backups/volumes:/backup" alpine \
  sh -c "cd / &amp;&amp; tar czf /backup/${VOL}_$(date +%F).tar.gz vol"
</code></pre>
<h3>Restore the volume</h3>
<pre><code class="language-bash">VOL=n8n_storage   # change me
# CAUTION: this overwrites the volume contents
docker run --rm -v ${VOL}:/vol -v "$PWD/backups/volumes:/backup" alpine \
  sh -c "cd / &amp;&amp; rm -rf vol/* &amp;&amp; tar xzf /backup/${VOL}_YYYY-MM-DD.tar.gz"
</code></pre>
<hr>
<h2>Full-Stack Backup Script (optional)</h2>
<p>Create <code inline="">scripts/backup_all.sh</code> and make it executable (<code inline="">chmod +x scripts/backup_all.sh</code>).</p>
<pre><code class="language-bash">#!/usr/bin/env bash
set -euo pipefail
TS=$(date +%F-%H%M)
BASE="backups/$TS"
mkdir -p "$BASE"/{postgres,minio,qdrant,neo4j,clickhouse,prometheus,grafana,n8n,open-webui,flowise,volumes}

# Postgres logical dump
docker compose exec -T postgres pg_dump -U postgres -d postgres -Fc &gt; "$BASE/postgres/postgres.dump"

echo "[+] Snapshotting named volumes..."
vol_backup(){
  local VOL="$1"; local OUTDIR="$2"; local NAME=$(echo "$VOL" | tr '/' '_')
  docker run --rm -v "$VOL":/vol -v "$BASE/$OUTDIR":/backup alpine \
    sh -c "cd / &amp;&amp; tar czf /backup/${NAME}.tar.gz vol"
}
# Core app/data volumes (edit to match your compose)
vol_backup n8n_storage n8n
vol_backup open-webui open-webui
vol_backup flowise flowise
vol_backup qdrant_storage qdrant
vol_backup grafana-data grafana
vol_backup prometheus-data prometheus
vol_backup portainer_data volumes
vol_backup netdataconfig volumes
vol_backup netdatalib volumes
vol_backup netdatacache volumes

# Prometheus on-line snapshot (metadata only; data already included via volume tar)
curl -s -XPOST http://localhost:9090/api/v1/admin/tsdb/snapshot?skip_head=false &gt;/dev/null || true

echo "[✓] Backups written to $BASE"
</code></pre>
<hr>
<h2>Restore Playbook (order matters)</h2>
<ol>
<li>
<p><strong>Stop dependent services</strong>: e.g., <code inline="">docker compose stop n8n grafana prometheus qdrant neo4j clickhouse</code></p>
</li>
<li>
<p><strong>Databases first</strong>:</p>
<ul>
<li>
<p>Postgres: <code inline="">pg_restore</code> from <code inline="">.dump</code></p>
</li>
<li>
<p>Qdrant/Neo4j/ClickHouse: restore volumes (or use native restore)</p>
</li>
</ul>
</li>
<li>
<p><strong>Object storage</strong>:</p>
<ul>
<li>
<p>MinIO: <code inline="">mc mirror</code> back or restore volume</p>
</li>
</ul>
</li>
<li>
<p><strong>Observability</strong>:</p>
<ul>
<li>
<p>Prometheus/Grafana volumes back, then start them</p>
</li>
</ul>
</li>
<li>
<p><strong>Apps</strong>:</p>
<ul>
<li>
<p>n8n, Open WebUI, Flowise volumes back, then start</p>
</li>
</ul>
</li>
<li>
<p><strong>Bring up stack</strong>: <code inline="">docker compose up -d</code></p>
</li>
<li>
<p><strong>Verify</strong>: Prometheus <code inline="">/targets</code>, Grafana dashboards, n8n UI</p>
</li>
</ol>
<blockquote>
<p>Perform a <strong>dry-run restore</strong> to a scratch machine/VM quarterly.</p>
</blockquote>
<hr>
<h2>Retention &amp; Storage</h2>
<ul>
<li>
<p>Keep <strong>daily</strong> for 7 days, <strong>weekly</strong> for 4 weeks, <strong>monthly</strong> for 3–6 months (adjust to your needs).</p>
</li>
<li>
<p>Store copies <strong>off-host</strong> (another disk or cloud bucket). Encrypt if sensitive.</p>
</li>
<li>
<p>Track backup sizes; prune old snapshots to save space.</p>
</li>
</ul>
<hr>
<h2>Troubleshooting</h2>
<ul>
<li>
<p><code inline="">permission denied</code> when tarring volumes → run shell as a user permitted to access Docker; on Linux, add yourself to the <code inline="">docker</code> group or use <code inline="">sudo</code>.</p>
</li>
<li>
<p>Restores don’t reflect → container still running; stop it before replacing its volume.</p>
</li>
<li>
<p>Postgres restore errors → drop objects or use <code inline="">--clean --if-exists</code>; ensure dump/restore versions are compatible.</p>
</li>
<li>
<p>Qdrant snapshot fails → confirm collection name and that service is reachable at <code inline="">localhost:6333</code> (or mapped port).</p>
</li>
</ul>
</ul>
<p><em>Last updated: Sep 13, 2025</em></p></body></html><!--EndFragment-->
</body>
</html>