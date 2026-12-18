---
description: >-
  Docker worker for AI Supervisor: installing it on a Linux server from
  scratch, NVIDIA GPU, connecting it to MikoPBX, checking that it works,
  removing it, and updating the images without downloading the models again.
---

# Docker worker (Linux)

The **Docker worker** is a container that analyzes calls locally with AI on your Linux server. It takes jobs from the queue of the **Local AI Supervisor** module, analyzes the transcript with a local language model, detects emotions in the call recording and sends the result back to the PBX. Transcripts and recordings never leave your network.

The Docker worker is an alternative to the [AI Supervisor Worker application for macOS](miko-ai-worker.md). Both share the same analysis logic: prompts, result schema, linking of findings to transcript lines and quality criteria are identical, so the result does not depend on which worker took the job.

The image is published on Docker Hub: [`excla1m/mikopbx-ai-supervisor-worker`](https://hub.docker.com/r/excla1m/mikopbx-ai-supervisor-worker). The `latest` tag always points to the latest stable version.

### How it works

The worker consists of two containers started with plain `docker run` commands. They talk to each other over a separate Docker network, `ai-supervisor`:

| Container              | Image                                  | What it does                                                                                                         |
| ---------------------- | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `ai-supervisor-worker` | `excla1m/mikopbx-ai-supervisor-worker` | Connection to MikoPBX, job queue, prompts, validation of the model output, voice emotion analysis (SenseVoice, on the CPU) |
| `ai-supervisor-ollama` | `ollama/ollama`                        | The local language model. If the server has an NVIDIA GPU, the model runs on it                                       |

The worker does not pick calls and does not keep a server-side queue: the module in MikoPBX decides which calls are analyzed, with which model and which components.

### Requirements

| Component | Minimum                                                                     | Recommended                                                 |
| --------- | --------------------------------------------------------------------------- | ----------------------------------------------------------- |
| OS        | 64-bit Linux (x86\_64 or arm64)                                             | Ubuntu Server 24.04 LTS or Debian 12                        |
| CPU       | 4 cores with AVX2                                                           | 6-8 cores                                                   |
| Memory    | 8 GB                                                                        | 16 GB                                                       |
| GPU       | optional                                                                    | NVIDIA with 8 GB of video memory or more, Turing or newer   |
| Disk      | 40 GB                                                                       | 60 GB                                                       |
| Docker    | Docker Engine                                                               | latest stable version                                       |
| MikoPBX   | **Local AI Supervisor** module with worker API v2 support                   | latest module version                                       |
| Network   | outbound HTTPS to MikoPBX, Docker Hub, registry.ollama.ai and huggingface.co | same                                                        |

{% hint style="warning" %}
Without a GPU the model runs on the CPU. This is fine for a small call volume on a server with a modern CPU (AVX2, 8 cores or more). On old CPUs without AVX2 the analysis of one call may not fit into the time the module allows. For continuous work an NVIDIA GPU is recommended: a call is analyzed in tens of seconds.
{% endhint %}

### Models

The model is selected in MikoPBX: **Settings** → **AI analysis**. Every job comes with its own model profile, and the worker downloads the model into Ollama if it is not there yet.

| Profile in MikoPBX                  | Ollama model | Size   | Memory (GPU or RAM) | When to choose                                         |
| ----------------------------------- | ------------ | ------ | ------------------- | ------------------------------------------------------ |
| **Qwen3.5 4B Q4** (recommended)     | `qwen3.5:4b` | 3.3 GB | 4-6 GB              | Everyday call analysis, fast                           |
| **Qwen3.5 9B Q4** (higher quality)  | `qwen3.5:9b` | 6.6 GB | 8-12 GB             | Complex and long conversations; needs a 12 GB GPU      |

For voice emotion analysis the worker downloads the **SenseVoice Small** model (ONNX, about 240 MB) into the `ai-supervisor-models` volume on the first such job and verifies the checksum of every file.

{% hint style="info" %}
If the model does not fit into the video memory, Ollama moves some layers to the CPU and the analysis slows down. Check the placement with `docker exec ai-supervisor-ollama ollama ps` (see **Checking that it works**).
{% endhint %}

### Step 1. Preparing the server

Install Docker:

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"      # to run docker without sudo
newgrp docker                        # or log in again
```

{% hint style="info" %}
If `get.docker.com` is not reachable from the server, install Docker from the [official Docker repository](https://docs.docker.com/engine/install/ubuntu/) or from the distribution packages: `sudo apt-get install -y docker.io`.
{% endhint %}

Check the installation and the CPU:

```bash
docker version
uname -m                                       # x86_64 or aarch64
grep -o -w avx2 /proc/cpuinfo | head -1        # must print avx2 on x86_64
```

Check access to MikoPBX and Docker Hub:

```bash
curl -skI https://<mikopbx-address> | head -1
curl -sI https://registry-1.docker.io/v2/ | head -1   # 401 is fine, the registry is reachable
```

### Step 2. NVIDIA GPU (optional)

Skip this step if there is no GPU: the model will run on the CPU.

1. Install the NVIDIA driver 550 or newer. On Ubuntu:

   ```bash
   sudo ubuntu-drivers install
   sudo reboot
   ```

2. Check that the driver sees the card:

   ```bash
   nvidia-smi
   ```

3. Install the NVIDIA Container Toolkit so that Docker can pass the GPU to containers:

   ```bash
   curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
     | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
   curl -fsSL https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
     | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
     | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
   sudo apt-get update
   sudo apt-get install -y nvidia-container-toolkit
   sudo nvidia-ctk runtime configure --runtime=docker
   sudo systemctl restart docker
   ```

4. Check the GPU inside a container:

   ```bash
   docker run --rm --gpus all ubuntu nvidia-smi
   ```

   The command must show your GPU, for example:

   ```
   NVIDIA GeForce GTX 1080, 8192 MiB
   ```

### Step 3. Preparing MikoPBX

1. Open **Modules** → **Local AI Supervisor** → **Settings** → **Workers**.
2. Click **Generate API key**.
3. Copy the key: it is shown only once and is no longer available after the page is reloaded.
4. In **Settings** → **AI analysis**, check the selected model (see **Models**).

If the module is being set up for the first time, the key can be created in the setup wizard on the **Local worker** step: click **Generate API key**; the macOS application does not need to be downloaded.

{% hint style="info" %}
Create a separate key for each worker: a key is bound to one worker.
{% endhint %}

### Step 4. Pulling the images

```bash
docker pull excla1m/mikopbx-ai-supervisor-worker:latest
docker pull ollama/ollama:0.34.2
```

Docker picks the server architecture (x86\_64 or arm64) automatically. The worker image takes about 1 GB on disk, the Ollama image about 7-9 GB.

### Step 5. Starting Ollama

Create the network the worker uses to reach Ollama, and start the language model container:

```bash
docker network create ai-supervisor

docker run -d --name ai-supervisor-ollama \
  --restart unless-stopped \
  --network ai-supervisor --network-alias ollama \
  --gpus all \
  -e OLLAMA_NUM_PARALLEL=1 \
  -e OLLAMA_KEEP_ALIVE=30m \
  -v ai-supervisor-ollama:/root/.ollama \
  ollama/ollama:0.34.2
```

{% hint style="info" %}
If there is no GPU, remove the `--gpus all \` line from the command: the model will run on the CPU.
{% endhint %}

| Parameter                                        | Purpose                                                                                |
| ------------------------------------------------ | -------------------------------------------------------------------------------------- |
| `--network ai-supervisor --network-alias ollama` | The worker finds Ollama on the `ai-supervisor` network by the name `ollama`.           |
| `--gpus all`                                     | Passes the NVIDIA GPU to the Ollama container. The worker itself does not need a GPU.  |
| `OLLAMA_NUM_PARALLEL=1`                          | The worker analyzes one call at a time, so Ollama does not split memory between requests. |
| `OLLAMA_KEEP_ALIVE=30m`                          | The model stays loaded between jobs and is not re-read from disk for every call.      |
| `-v ai-supervisor-ollama:/root/.ollama`          | The volume with the downloaded language models. It is kept when the container is removed or updated. |

The Ollama port is not published: only the worker reaches it over the internal Docker network.

### Step 6. Connecting to MikoPBX

Run the setup wizard:

```bash
docker run --rm -it --network ai-supervisor \
  -v ai-supervisor-data:/data \
  -v ai-supervisor-models:/models \
  excla1m/mikopbx-ai-supervisor-worker:latest setup
```

The wizard asks a few questions:

1. **MikoPBX address**: `https://<mikopbx-address>` without a path.
2. **Whether to verify the MikoPBX certificate**: press Enter to keep the default answer (no, see **TLS**).
3. **Worker key**: paste the key from step 3. The characters are not shown while you type, and that is expected.
4. **Worker name**: how it is shown in the **Workers** section.
5. **Local model address**: press Enter to keep `http://ollama:11434/v1`.
6. **Model to prepare**: the model the worker downloads before the first job. Enter the model of the profile selected in MikoPBX: `qwen3.5:4b` or `qwen3.5:9b`.

The wizard then checks the connection and saves the settings in the `ai-supervisor-data` volume. A successful setup looks like this:

```
AI Supervisor Worker setup. Settings are saved to /data/config.json.
In MikoPBX open AI Supervisor → Workers and generate a worker API key first.

PBX address (https://host[:port]): https://pbx.example.com
Verify the PBX certificate? (yes/no; no accepts a self-signed one) [no]:
Worker API key:
Worker name shown in MikoPBX [Docker AI worker]: Docker AI worker
Local AI runtime (OpenAI-compatible or Ollama URL) [http://ollama:11434/v1]:
Model to prepare before the first job [qwen3.5:4b]:

Checking the PBX…
  OK: ModuleAISupervisor 1.209, worker API v3; key accepted
Checking the local AI runtime…
  Reachable: Local runtime is reachable, but model "qwen3.5:4b" is not installed yet.

Saved. Worker UID ai-docker-51f331225c254d6f. Start the worker with `docker compose up -d`.
```

On the first installation Ollama has no models yet, so the last check reports `model "qwen3.5:4b" is not installed yet`. That is fine: the model is downloaded after the start. Skip the `docker compose` hint in the last line and go on to step 7.

The key and the PBX address are kept in the volume, so the start command does not need them. To change the address, key, name or model, run the wizard again and re-create the worker container (see **Updating the worker**). The worker UID is kept in the volume and does not change.

<details>

<summary>Non-interactive setup (for scripts)</summary>

Save the key to a file readable by the container user (uid 10001) and pass the answers as flags:

```bash
install -m 600 /dev/null worker.key
nano worker.key                                   # paste the key and save
sudo chown 10001 worker.key

docker run --rm --network ai-supervisor \
  -v ai-supervisor-data:/data \
  -v ai-supervisor-models:/models \
  -v "$PWD/worker.key:/run/worker.key:ro" \
  excla1m/mikopbx-ai-supervisor-worker:latest setup \
  --pbx-url https://<mikopbx-address> \
  --token-file /run/worker.key \
  --name "Docker AI worker" \
  --ai-model qwen3.5:4b \
  --yes

sudo rm -f worker.key                             # the key is already saved in the volume
```

</details>

### Step 7. Starting the worker

```bash
docker run -d --name ai-supervisor-worker \
  --restart unless-stopped \
  --network ai-supervisor \
  -v ai-supervisor-data:/data \
  -v ai-supervisor-models:/models \
  excla1m/mikopbx-ai-supervisor-worker:latest
```

| Parameter                         | Purpose                                                        |
| --------------------------------- | -------------------------------------------------------------- |
| `--restart unless-stopped`        | The worker starts on its own after a server reboot.            |
| `--network ai-supervisor`         | The network where the worker finds Ollama.                     |
| `-v ai-supervisor-data:/data`     | The volume with the settings, key and worker UID.              |
| `-v ai-supervisor-models:/models` | The volume with the SenseVoice model for voice emotion analysis. |

Watch the log:

```bash
docker logs -f ai-supervisor-worker
```

On first start the worker registers in MikoPBX and downloads the model into Ollama (`qwen3.5:4b` is 3.3 GB, a few minutes), then starts taking jobs. If MikoPBX selects another model for a call, the worker downloads that one too, like `qwen3.5:9b` in the example below:

```
INFO [worker] PBX https://pbx.example.com, TLS verification disabled (any PBX certificate is accepted)
INFO [worker] Local AI http://ollama:11434/v1, model qwen3.5:4b until the PBX assigns one
INFO [worker] AI Supervisor Worker 0.1.27 (linux) starting as Docker AI worker [ai-docker-51f331225c254d6f]
INFO [ai-worker] Registered AI worker (server id 9), server poll interval 15.0s
INFO [ai-model] Model qwen3.5:4b is missing. Downloading it before continuing.
INFO [ai-model] Local AI endpoint is reachable and model "qwen3.5:4b" is installed.
INFO [ai-worker] Claimed AI job #2338 call=mikopbx-1797259166.11 model=qwen3.5:9b
INFO [ai-model] Model qwen3.5:9b is missing. Downloading it before continuing.
INFO [ai-model] Local AI endpoint is reachable and model "qwen3.5:9b" is installed.
INFO [ai-runtime] Validated local AI JSON for job #2338
INFO [ai-worker] Submitted AI result for job #2338
```

Press **Ctrl+C** to stop watching the log; the worker keeps running.

### Checking that it works

1. In MikoPBX, the worker appears in **Settings** → **Workers** with the **Online** status and its IP address.
2. The `status` command shows the state and the job counter:

   ```bash
   docker exec ai-supervisor-worker ai-supervisor-worker status
   ```

   ```
   State:        processing a job
   Stage:        Analyzing — Analyzing AI job #2339
   Job:          #2339 call mikopbx-1797258902.8 (25 %)
   Job time:     running 3 s, no progress for 3 s (limits 20 min 0 s / 2 h 0 min)
   PBX:          https://pbx.example.com (Connected)
   Worker:       Docker AI worker [ai-docker-51f331225c254d6f]
   Model:        qwen3.5:9b — Local AI endpoint is reachable and model "qwen3.5:9b" is installed.
   Voice:        skipped
   Uptime:       15 min 11 s
   Jobs:         1 done, 0 failed, 0 handed back
   Last poll:    4 s ago
   Heartbeat:    3 s ago
   Updated:      3 s ago
   ```

   While the model is downloading, the `Stage` and `Model` lines show the progress, for example `Installing model qwen3.5:9b: pulling 02d45dc1cf45 100% (1.3 GB of 5.63 GB)`.

3. The `check` command checks the key, the model and the voice analysis runtime without running jobs:

   ```bash
   docker exec ai-supervisor-worker ai-supervisor-worker check
   ```

   ```
   Worker:      Docker AI worker [ai-docker-51f331225c254d6f]
   TLS:         disabled (any PBX certificate is accepted)
   Job types:   Taking every job type
   PBX:         OK — https://pbx.example.com: ModuleAISupervisor 1.209, worker API v3; key accepted
   Local AI:    OK — http://ollama:11434/v1: Local AI endpoint is reachable and model "qwen3.5:4b" is installed.
   ONNX:        OK — ONNX Runtime 1.29.0
   ```

4. With a GPU, check that the whole model is loaded into it:

   ```bash
   docker exec ai-supervisor-ollama ollama ps
   ```

   ```
   NAME          ID              SIZE      PROCESSOR    CONTEXT    UNTIL
   qwen3.5:4b    d8b0f5e9760c    3.3 GB    100% GPU     8192       29 minutes from now
   ```

   A value such as `13%/87% CPU/GPU` means the model did not fit into the video memory and part of the work runs on the CPU. Choose a smaller model profile or reduce the context size in MikoPBX. Without a GPU this column shows `100% CPU`.

5. The log shows call analysis jobs and voice emotion jobs. On the first voice job the worker downloads the SenseVoice model:

   ```
   INFO [ai-worker] Claimed AI job #1565 call=mikopbx-1792728833.20 model=qwen3.5:4b
   INFO [ai-worker] Submitted AI result for job #1565
   INFO [ai-worker] Claimed Voice Acoustic Emotion job #1567 call=mikopbx-1792739827.22 model=auto
   INFO [voice-analytics] Acoustic model SenseVoice Small (ONNX) is missing. Downloading it before acoustic patch.
   INFO [voice-model] SenseVoice Small (ONNX): ready
   INFO [voice-analytics] Submitted acoustic voice result for job #1567
   ```

6. The call card shows the summary, the scores and, if the component is enabled, the voice emotions.

On a GPU, a call is usually analyzed with `qwen3.5:4b` in 30-60 seconds, and voice emotions take 5-20 seconds.

### Management

| Task                             | Command                                                          |
| -------------------------------- | ---------------------------------------------------------------- |
| State                            | `docker exec ai-supervisor-worker ai-supervisor-worker status`   |
| Check connection, key and model  | `docker exec ai-supervisor-worker ai-supervisor-worker check`    |
| Version                          | `docker exec ai-supervisor-worker ai-supervisor-worker version`  |
| Worker log                       | `docker logs -f --tail 100 ai-supervisor-worker`                 |
| Loaded models                    | `docker exec ai-supervisor-ollama ollama ps`                     |
| Stop                             | `docker stop -t 90 ai-supervisor-worker ai-supervisor-ollama`    |
| Start                            | `docker start ai-supervisor-ollama ai-supervisor-worker`         |
| Restart the worker               | `docker restart -t 90 ai-supervisor-worker`                      |

The `-t 90` option gives the current job up to 90 seconds to finish or return to the MikoPBX queue. New calls wait in the queue meanwhile.

### Configuration with environment variables

Instead of the setup wizard, you can pass the parameters in the worker start command with `-e` flags, for example `-e PBX_URL=https://<mikopbx-address> -e WORKER_TOKEN=<worker-key>`. A non-empty environment variable always takes precedence over the value saved by the wizard.

With several variables it is handier to save them to a file and pass it with `--env-file`:

```bash
install -m 600 /dev/null ~/ai-supervisor-worker.env
cat > ~/ai-supervisor-worker.env <<'EOF'
PBX_URL=https://<mikopbx-address>
WORKER_TOKEN=<worker-key>
WORKER_NAME=Docker AI worker
AI_MODEL=qwen3.5:4b
EOF

docker run -d --name ai-supervisor-worker \
  --restart unless-stopped \
  --network ai-supervisor \
  --env-file ~/ai-supervisor-worker.env \
  -v ai-supervisor-data:/data \
  -v ai-supervisor-models:/models \
  excla1m/mikopbx-ai-supervisor-worker:latest
```

| Variable                             | Default                  | Purpose                                                                                       |
| ------------------------------------ | ------------------------ | --------------------------------------------------------------------------------------------- |
| `PBX_URL`                            | -                        | MikoPBX address: `https://host[:port]`, no path                                               |
| `WORKER_TOKEN` / `WORKER_TOKEN_FILE` | -                        | Worker key as a string or a path to a file inside the container                               |
| `WORKER_NAME`                        | `Docker AI worker`       | Name in the **Workers** section                                                               |
| `WORKER_UID`                         | generated automatically  | Stable identity; a key is bound to one UID                                                    |
| `PBX_TLS_VERIFY`                     | `false`                  | `true` rejects an untrusted MikoPBX certificate                                               |
| `PBX_CA_FILE`                        | -                        | Extra CA (PEM or DER) when TLS verification is on                                             |
| `AI_BASE_URL`                        | `http://ollama:11434/v1` | Local model address: Ollama or an OpenAI-compatible server                                    |
| `AI_MODEL`                           | `qwen3.5:4b`             | Model the worker downloads before the first job. The analysis model is selected in MikoPBX    |
| `AI_TIMEOUT`                         | `300`                    | Limit for one model request, seconds (the MikoPBX profile may override it)                    |
| `POLL_INTERVAL`                      | `15`                     | Pause between queue polls when idle, seconds                                                  |
| `HEARTBEAT_INTERVAL`                 | `60`                     | Job lease renewal interval, seconds                                                           |
| `API_TIMEOUT`                        | `30`                     | Limit for one MikoPBX request, seconds                                                        |
| `ACOUSTIC_TIMEOUT`                   | `60`                     | Limit for voice emotion analysis of one call, seconds                                         |
| `ONNX_THREADS`                       | `0`                      | CPU threads for voice analysis, `0` - all cores                                               |
| `LOG_LEVEL`                          | `INFO`                   | `DEBUG`, `INFO`, `WARNING`, `ERROR`                                                           |

{% hint style="info" %}
`AI_MODEL` is optional: if MikoPBX selects another model, the worker downloads it on the first job. The variable prepares the model in advance so the first job does not wait for a multi-gigabyte download.
{% endhint %}

<details>

<summary>Extra hardening of the worker container</summary>

The worker does not need to write outside its volumes or any extra privileges. To restrict the container and the log size, add these flags to the start command:

```bash
docker run -d --name ai-supervisor-worker \
  --restart unless-stopped \
  --network ai-supervisor \
  --read-only --tmpfs /tmp:size=512m \
  --cap-drop ALL --security-opt no-new-privileges:true \
  --log-opt max-size=20m --log-opt max-file=5 \
  -v ai-supervisor-data:/data \
  -v ai-supervisor-models:/models \
  excla1m/mikopbx-ai-supervisor-worker:latest
```

| Flag                                          | Purpose                                                                          |
| --------------------------------------------- | -------------------------------------------------------------------------------- |
| `--read-only`, `--tmpfs /tmp`                 | The container can write only to its volumes and to the in-memory `/tmp` directory. |
| `--cap-drop ALL`, `no-new-privileges`         | The worker runs without privileges as uid 10001.                                 |
| `--log-opt max-size=20m --log-opt max-file=5` | The Docker log takes no more than 100 MB.                                        |

</details>

### Model on another server

If the language model already runs on another server (Ollama, vLLM, LM Studio or another OpenAI-compatible server), you do not need the Ollama container or the `ai-supervisor` network. Start only the worker and give it the server address:

```bash
docker run -d --name ai-supervisor-worker \
  --restart unless-stopped \
  -e AI_BASE_URL=http://<server-address>:11434/v1 \
  -v ai-supervisor-data:/data \
  -v ai-supervisor-models:/models \
  excla1m/mikopbx-ai-supervisor-worker:latest
```

In this case enter the server address in the setup wizard too, instead of `http://ollama:11434/v1`. The model for each job is still selected in MikoPBX, so it must be available on that server.

### TLS

Certificate verification is off by default: the worker accepts any MikoPBX certificate (self-signed, issued for another name, a PBX reached by IP), and the traffic is still encrypted. This matches AI Supervisor Worker for macOS.

To reject untrusted certificates, turn verification on in the setup wizard or set `PBX_TLS_VERIFY=true`. The system CA store is used. For your own certificate authority, mount its file into the container, for example `-v /opt/ca.pem:/run/ca.pem:ro`, and set `PBX_CA_FILE=/run/ca.pem`.

### Troubleshooting

| Symptom                                                                | Cause and fix                                                                                                                                      |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `status`: `update required (module or worker)`                         | The module and worker versions are not compatible. Update **Local AI Supervisor** or the worker image (see **Updating the worker**). The worker re-checks every 15 minutes. |
| `status`: `the PBX rejected the worker key`                            | The key was deleted, mistyped or is already bound to another worker. Generate a new key in **Workers** and run the setup wizard again.           |
| `status`: `PBX unreachable, waiting to retry`                          | No connection to MikoPBX. Check `curl -skI https://<mikopbx-address>` from the server. The worker retries with a growing interval up to 30 minutes. |
| `check`: `Local AI endpoint is unavailable: Could not resolve host: ollama` | The worker container was started without `--network ai-supervisor`, or Ollama was started without `--network-alias ollama`. Re-create the container with these options. |
| `could not select device driver "nvidia"` when starting Ollama         | The NVIDIA Container Toolkit is not installed or Docker was not restarted after configuring it. Repeat step 2.                                   |
| `ollama ps` shows `100% CPU` although there is a GPU                   | The Ollama container was started without `--gpus all`. Re-create it with this option and check `docker run --rm --gpus all ubuntu nvidia-smi`. |
| `ollama ps` shows `CPU/GPU`, analysis is slow                          | The model does not fit into the video memory. Select the **Qwen3.5 4B Q4** profile or reduce the context size in MikoPBX.                         |
| Jobs end with a timeout                                                | The model is too slow, usually on a CPU without a GPU. Use a GPU or a server with a faster CPU.                                                    |
| The model is not downloaded                                            | No access to registry.ollama.ai. Allow outbound HTTPS for the server or proxy.                                                                    |
| The SenseVoice model is not downloaded                                 | No access to huggingface.co. Allow outbound HTTPS for the server or proxy.                                                                        |
| `docker pull` fails with `connection reset` or a timeout               | No access to Docker Hub. Allow outbound HTTPS to `registry-1.docker.io` and `production.cloudfront.docker.com` or configure a registry mirror.    |
| TLS error on connect                                                   | Certificate verification is on and the MikoPBX certificate is untrusted. Turn verification off or pass your CA.                                    |
| The container is `unhealthy`                                           | The worker loop has not reported for 10 minutes. Check `docker logs --tail 200 ai-supervisor-worker`.                                              |

### Data and security

| Data                 | Where it is stored                                                 |
| -------------------- | ------------------------------------------------------------------ |
| Language models      | `ai-supervisor-ollama` volume                                      |
| SenseVoice model     | `ai-supervisor-models` volume (`/models`)                          |
| Settings and key     | `ai-supervisor-data` volume, `/data/config.json` with mode 600     |
| Worker UID           | `ai-supervisor-data` volume, `/data/worker_uid`                    |
| Logs                 | Docker log and a file in `/data/logs`                              |
| Temporary recordings | `ai-supervisor-data` volume, deleted after the job                 |

The worker connects to MikoPBX with outbound HTTPS requests only, receives transcripts and recordings only for the jobs assigned to it and does not keep them after processing. The language model runs inside your network and does not send data to external services. The worker key grants access only to the AI Supervisor module API.

### Removing

```bash
docker stop -t 90 ai-supervisor-worker ai-supervisor-ollama
docker rm ai-supervisor-worker ai-supervisor-ollama
docker network rm ai-supervisor
docker volume rm ai-supervisor-data ai-supervisor-models ai-supervisor-ollama   # models, settings and UID
docker image rm excla1m/mikopbx-ai-supervisor-worker:latest ollama/ollama:0.34.2
```

Then delete this worker's access key in MikoPBX in the **Workers** section. If you keep the volumes, the models do not need to be downloaded again after reinstalling.

### Updating the worker

The language models, the SenseVoice model, the settings and the worker UID live in the `ai-supervisor-ollama`, `ai-supervisor-models` and `ai-supervisor-data` volumes, not in the containers. So to update, you only replace a container with a new one from a fresh image: the volumes stay in place, and the models are not downloaded again.

#### Updating the worker

1. Pull the new image version:

   ```bash
   docker pull excla1m/mikopbx-ai-supervisor-worker:latest
   ```

2. Stop and remove the current worker container. The volumes are not removed, and the Ollama container keeps running:

   ```bash
   docker stop -t 90 ai-supervisor-worker
   docker rm ai-supervisor-worker
   ```

3. Start the worker with the same command as in step 7:

   ```bash
   docker run -d --name ai-supervisor-worker \
     --restart unless-stopped \
     --network ai-supervisor \
     -v ai-supervisor-data:/data \
     -v ai-supervisor-models:/models \
     excla1m/mikopbx-ai-supervisor-worker:latest
   ```

   If you started the worker with extra flags (`--env-file`, `-e AI_BASE_URL` and others), repeat that whole command.

4. Check the version and the connection:

   ```bash
   docker exec ai-supervisor-worker ai-supervisor-worker version
   docker exec ai-supervisor-worker ai-supervisor-worker check
   ```

   ```
   ai-supervisor-worker 0.1.27, ONNX Runtime 1.29.0
   ```

   The log shows that the worker stayed the same (the same UID), and the model is already in Ollama and is not downloaded again:

   ```
   INFO [worker] AI Supervisor Worker 0.1.27 (linux) starting as Docker AI worker [ai-docker-51f331225c254d6f]
   INFO [ai-worker] Registered AI worker (server id 9), server poll interval 15.0s
   INFO [ai-model] Local AI endpoint is reachable and model "qwen3.5:4b" is installed.
   INFO [ai-worker] Claimed AI job #2340 call=mikopbx-1797258783.5 model=qwen3.5:9b
   INFO [ai-model] Local AI endpoint is reachable and model "qwen3.5:9b" is installed.
   ```

5. Remove the old image so it does not take disk space:

   ```bash
   docker image prune -f
   ```

#### Updating Ollama

The Ollama image is pinned to a specific version. To move to a new one, repeat the same steps for the `ai-supervisor-ollama` container with the new tag instead of `0.34.2`:

```bash
docker pull ollama/ollama:<new-version>
docker stop ai-supervisor-ollama
docker rm ai-supervisor-ollama

docker run -d --name ai-supervisor-ollama \
  --restart unless-stopped \
  --network ai-supervisor --network-alias ollama \
  --gpus all \
  -e OLLAMA_NUM_PARALLEL=1 \
  -e OLLAMA_KEEP_ALIVE=30m \
  -v ai-supervisor-ollama:/root/.ollama \
  ollama/ollama:<new-version>
```

The downloaded language models are kept in the `ai-supervisor-ollama` volume and are available to the new version right away: check it with `docker exec ai-supervisor-ollama ollama list`. If the worker was analyzing a call while Ollama restarted, the job returns to the MikoPBX queue without using up an attempt (the log shows `Released AI job ... lease without consuming an attempt`) and is processed again.

{% hint style="warning" %}
Do not remove the volumes when updating and do not run `docker volume prune` on them: they hold the downloaded models and the UID the worker key is bound to.
{% endhint %}

To pin a specific worker version, use a tag such as `excla1m/mikopbx-ai-supervisor-worker:<version>-cpu` instead of `latest`, for example `0.1.27-cpu`. The list of versions is on the **Tags** tab on [Docker Hub](https://hub.docker.com/r/excla1m/mikopbx-ai-supervisor-worker/tags).

{% hint style="info" %}
The `cpu` suffix refers to the worker itself: it does not need a GPU. The GPU is used by the Ollama container, so the same image also works on servers with NVIDIA.
{% endhint %}

<details>

<summary>If the worker was installed with docker compose</summary>

With the previous instructions, the models and settings are kept in the `ai-supervisor-worker_data`, `ai-supervisor-worker_models` and `ai-supervisor-worker_ollama` volumes. To switch to plain Docker and keep them:

1. In the directory with `compose.yaml`, stop the containers without removing the volumes:

   ```bash
   cd /opt/mikopbx-ai-supervisor-worker
   docker compose down
   ```

2. Follow steps 5 and 7 of this guide (the network, Ollama and the worker), replacing the volume names:

   * `ai-supervisor-ollama` → `ai-supervisor-worker_ollama`
   * `ai-supervisor-data` → `ai-supervisor-worker_data`
   * `ai-supervisor-models` → `ai-supervisor-worker_models`

You do not need to run the setup wizard: the settings are already in the volume. From then on, use these volume names in every command on this page. If the settings were in a `.env` file, pass it with `--env-file /opt/mikopbx-ai-supervisor-worker/.env`.

</details>
