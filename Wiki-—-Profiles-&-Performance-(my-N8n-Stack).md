<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Profiles &amp; Performance</h1>
<blockquote>
<p>Scope: Infrastructure runtime profiles and performance tuning for <strong>My_N8N_Stack</strong>. This page covers CPU vs GPU modes, NVIDIA/AMD setup, external Ollama, and practical tuning knobs for the stack’s services. <strong>No workflows.</strong></p>
</blockquote>
<hr>
<h2>Overview</h2>
<p>The stack supports multiple run profiles so you can match performance to your hardware:</p>
<ul>
<li>
<p><strong><code inline="">cpu</code></strong> — Everything runs on CPU. Easiest to start, lowest resource demands, slowest LLM inference.</p>
</li>
<li>
<p><strong><code inline="">gpu-nvidia</code></strong> — Uses <strong>NVIDIA GPU</strong> acceleration for Ollama. Best throughput/latency on supported cards.</p>
</li>
<li>
<p><strong><code inline="">gpu-amd</code></strong> — Uses <strong>AMD GPU</strong> (ROCm, Linux only) for Ollama. Good performance on compatible GPUs.</p>
</li>
<li>
<p><strong><code inline="">none</code></strong> — <strong>External Ollama</strong> (bring your own instance) while the rest of the stack runs locally. Great for Apple Silicon or remote GPU hosts.</p>
</li>
</ul>
<p>Start with CPU to validate the stack, then move to GPU when you’re ready.</p>
<hr>
<h2>Quick Start — Selecting a Profile</h2>
<p>Choose one profile at startup (examples):</p>
<pre><code class="language-bash"># CPU only
python start_services.py --profile cpu

# NVIDIA GPU
python start_services.py --profile gpu-nvidia

# AMD GPU (Linux only)
python start_services.py --profile gpu-amd

# External Ollama (e.g., Apple Silicon host)
python start_services.py --profile none
</code></pre>
<p>Stop everything cleanly:</p>
<pre><code class="language-bash">python start_services.py --down
</code></pre>
<hr>
<h2>Hardware &amp; OS Prerequisites</h2>
<h3>CPU profile</h3>
<ul>
<li>
<p>Any modern 4‑core+ CPU works; more cores → better LLM throughput.</p>
</li>
<li>
<p>Ensure <strong>16 GB RAM</strong> minimum recommended for comfortable multi‑service use.</p>
</li>
</ul>
<h3>NVIDIA (gpu-nvidia)</h3>
<ul>
<li>
<p>GPU with <strong>CUDA</strong> support (e.g., Turing/ Ampere/ Ada); <strong>8–24 GB VRAM</strong> recommended depending on model size.</p>
</li>
<li>
<p>Install <strong>NVIDIA drivers</strong> and <strong>nvidia‑container‑toolkit</strong> on the host.</p>
</li>
<li>
<p>Docker Engine must detect GPUs: <code inline="">docker run --gpus all nvidia/cuda:12.4.1-base nvidia-smi</code> should print your GPU.</p>
</li>
</ul>
<h3>AMD (gpu-amd)</h3>
<ul>
<li>
<p><strong>Linux only</strong> with <strong>ROCm</strong> support; check your GPU against ROCm compatibility list.</p>
</li>
<li>
<p>Install ROCm drivers and container runtime per AMD docs.</p>
</li>
<li>
<p>Validate GPU visibility with <code inline="">rocminfo</code> on host or ROCm base images.</p>
</li>
</ul>
<h3>External Ollama (none)</h3>
<ul>
<li>
<p>An existing <strong>Ollama</strong> host reachable from the Docker network (LAN or tunnel).</p>
</li>
<li>
<p>Set <code inline="">OLLAMA_HOST=http://&lt;host_or_ip&gt;:11434</code> in the environment for services that call Ollama.</p>
</li>
</ul>
<blockquote>
<p><strong>Windows:</strong> Use <strong>WSL2</strong> backend in Docker Desktop for better performance and GPU support.</p>
</blockquote>
<hr>
<h2>GPU Setup Tips</h2>
<h3>NVIDIA</h3>
<ol>
<li>
<p>Install drivers (matching your OS) and <strong>nvidia‑container‑toolkit</strong>.</p>
</li>
<li>
<p>Restart Docker, verify:</p>
</li>
</ol>
<pre><code class="language-bash">docker run --rm --gpus all nvidia/cuda:12.4.1-base nvidia-smi
</code></pre>
<ol start="3">
<li>
<p>Use the <code inline="">gpu-nvidia</code> profile. The compose file will pass <code inline="">--gpus all</code> to the Ollama container.</p>
</li>
</ol>
<p><strong>VRAM sizing</strong> (rules of thumb):</p>
<ul>
<li>
<p>7B models (quantized) → ~4–8 GB VRAM</p>
</li>
<li>
<p>13B models → ~8–16 GB VRAM</p>
</li>
<li>
<p>70B+ models → multi‑GPU or CPU offload; prefer external high‑VRAM host</p>
</li>
</ul>
<h3>AMD (ROCm)</h3>
<ol>
<li>
<p>Install ROCm and Docker integration per AMD docs.</p>
</li>
<li>
<p>Verify ROCm in containers (e.g., rocm base image + <code inline="">rocminfo</code>).</p>
</li>
<li>
<p>Run with the <code inline="">gpu-amd</code> profile (compose mounts and envs tailored accordingly).</p>
</li>
</ol>
<blockquote>
<p>ROCm support varies by distro and kernel; stick to recommended combos.</p>
</blockquote>
<hr>
<h2>External Ollama (<code inline="">none</code> profile)</h2>
<p>Use this when you:</p>
<ul>
<li>
<p>Already run <strong>Ollama</strong> on Apple Silicon (fast on M‑series), or</p>
</li>
<li>
<p>Have a remote GPU box and want your stack to call it.</p>
</li>
</ul>
<p>Set in <code inline="">.env</code> (or service-specific env):</p>
<pre><code class="language-ini">OLLAMA_HOST=http://host.docker.internal:11434  # on macOS/Windows host
# or LAN IP
# OLLAMA_HOST=http://192.168.1.50:11434
</code></pre>
<p>Ensure your services reference <code inline="">OLLAMA_HOST</code> instead of <code inline="">http://ollama:11434</code>.</p>
<hr>
<h2>Performance Tuning — By Component</h2>
<h3>1) Ollama (LLM runtime)</h3>
<p><strong>Env knobs</strong> (set in <code inline="">.env</code> or service env):</p>
<pre><code class="language-ini"># General
OLLAMA_NUM_THREADS=0          # 0 = auto (use all cores); set explicitly to cap
OLLAMA_KV_CACHE=default       # leave default unless tuning large models
OLLAMA_MAX_LOADED_MODELS=2    # limit concurrent loaded models to control VRAM/RAM
OLLAMA_KEEP_ALIVE=30m         # keep models warm to avoid reloads between calls
</code></pre>
<p><strong>Tips</strong></p>
<ul>
<li>
<p>Prefer <strong>quantized</strong> models for speed/VRAM, e.g., <code inline="">q4_K_M</code>, <code inline="">q5_K_M</code>, <code inline="">q8_0</code> depending on accuracy needs.</p>
</li>
<li>
<p>Pin a <strong>single primary model</strong> for most tasks to avoid constant unload/reload.</p>
</li>
<li>
<p>Use <strong>keep‑alive</strong> to reduce cold starts (tradeoff: more VRAM/RAM).</p>
</li>
<li>
<p>If VRAM is tight, reduce <code inline="">OLLAMA_MAX_LOADED_MODELS</code> to 1.</p>
</li>
</ul>
<h3>2) n8n (orchestration)</h3>
<ul>
<li>
<p>Run on <strong>Node.js LTS</strong> image shipped in the container.</p>
</li>
<li>
<p>For heavier parallelism, consider <strong>Queue Mode</strong> (separate workers) — out of scope for this base stack, but keep in mind for scale‑up.</p>
</li>
<li>
<p>Set execution concurrency in n8n settings cautiously; starving the DB or Ollama will hurt overall throughput.</p>
</li>
</ul>
<h3>3) Supabase/Postgres</h3>
<p>Basic, safe improvements (if you control Postgres config):</p>
<ul>
<li>
<p><code inline="">shared_buffers</code>: 25% of RAM (if standalone; with Supabase bundle keep defaults unless you know the impact).</p>
</li>
<li>
<p><code inline="">work_mem</code>: 16–64 MB for complex queries; don’t set globally too high.</p>
</li>
<li>
<p>Ensure <strong>SSD</strong> for Postgres volume.</p>
</li>
</ul>
<h3>4) Qdrant (Vector DB)</h3>
<ul>
<li>
<p>Place storage on <strong>fast SSD</strong>.</p>
</li>
<li>
<p>Tune collections (HNSW params) to your embedding density; defaults work well for most small/medium workloads.</p>
</li>
</ul>
<h3>5) Neo4j + Graphiti</h3>
<ul>
<li>
<p>Assign adequate container memory (via Docker Desktop resources) to smooth UI/queries.</p>
</li>
<li>
<p>Keep graph sizes modest; archive old nodes/relationships as needed.</p>
</li>
</ul>
<h3>6) Prometheus + Grafana</h3>
<ul>
<li>
<p><strong>Prometheus</strong>: set retention and TSDB storage size to avoid disk growth:</p>
</li>
</ul>
<pre><code class="language-yaml"># prometheus args example
--storage.tsdb.retention.time=15d
--storage.tsdb.wal-compression
</code></pre>
<ul>
<li>
<p><strong>Grafana</strong>: reduce dashboard auto‑refresh intervals if your host is modest.</p>
</li>
</ul>
<h3>7) MinIO</h3>
<ul>
<li>
<p>Use a dedicated data volume on SSD.</p>
</li>
<li>
<p>For large files, consider enabling multipart uploads and verify client concurrency.</p>
</li>
</ul>
<h3>8) Docker / Host</h3>
<ul>
<li>
<p><strong>CPU pinning</strong> and <strong>memory limits</strong> can be set in compose, but avoid starving DB/LLM containers.</p>
</li>
<li>
<p>Increase Docker Desktop resources (CPU/RAM) if UIs stutter.</p>
</li>
<li>
<p>Ensure swap is available (Linux) to avoid OOM kills during spikes.</p>
</li>
</ul>
<hr>
<h2>Benchmarking &amp; Validation</h2>
<h3>Quick LLM latency check</h3>
<pre><code class="language-bash"># Simple prompt (adjust URL per your setup)
curl -s http://localhost:11434/api/generate \
  -H 'Content-Type: application/json' \
  -d '{"model":"llama3","prompt":"Say hi in one sentence."}' | jq -r '.response'
</code></pre>
<p>Measure total time with <code inline="">time</code>:</p>
<pre><code class="language-bash">time curl -s http://localhost:11434/api/generate -H 'Content-Type: application/json' \
  -d '{"model":"llama3","prompt":"test"}' &gt; /dev/null
</code></pre>
<h3>GPU visibility</h3>
<pre><code class="language-bash"># NVIDIA
docker run --rm --gpus all nvidia/cuda:12.4.1-base nvidia-smi
# AMD (ROCm): use a ROCm-enabled base image and run rocminfo
</code></pre>
<h3>Prometheus targets health</h3>
<p>Visit <code inline="">http://localhost:9090/targets</code> and confirm services are <strong>UP</strong>.</p>
<hr>
<h2>Troubleshooting Performance</h2>
<ul>
<li>
<p><strong>Cold starts are slow</strong> → increase <code inline="">OLLAMA_KEEP_ALIVE</code> or keep a warm‑up call.</p>
</li>
<li>
<p><strong>Out of VRAM</strong> → lower model size/quantization; reduce <code inline="">OLLAMA_MAX_LOADED_MODELS</code>.</p>
</li>
<li>
<p><strong>High CPU load</strong> → cap <code inline="">OLLAMA_NUM_THREADS</code>; stagger n8n concurrency.</p>
</li>
<li>
<p><strong>Grafana sluggish</strong> → reduce auto‑refresh, simplify dashboards.</p>
</li>
<li>
<p><strong>Disk I/O bottlenecks</strong> → move Postgres/Qdrant/MinIO volumes to SSD.</p>
</li>
<li>
<p><strong>Containers OOM</strong> → increase Docker Desktop memory; lower parallelism.</p>
</li>
</ul>
<hr>
<h2>Recommendations (At-a-Glance)</h2>

Scenario | Profile | Notes
-- | -- | --
Laptop / minimal host | cpu | Keep services light; quantized models; low auto-refresh.
Windows + NVIDIA GPU | gpu-nvidia | Enable WSL2; verify nvidia-smi in containers.
Linux + AMD GPU | gpu-amd | Confirm ROCm support for your distro/GPU.
Apple Silicon Mac | none | Run Ollama on host; point stack via OLLAMA_HOST.
Remote GPU server | none | Tunnel or LAN to remote Ollama; keep stack local.


<hr>
<p><strong>Next:</strong> [[Environment Variables (Deep Dive)]]<br>
<em>Last updated: Sep 13, 2025</em></p></body></html><!--EndFragment-->
</body>
</html>