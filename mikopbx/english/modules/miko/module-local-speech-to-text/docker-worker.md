---
description: >-
  Docker worker for local transcription: installing it on a Linux server from
  scratch, connecting it to MikoPBX, checking that it works, removing it, and
  updating the image without downloading the models again.
---

# Connecting the Docker worker

The **Docker worker** is a container that recognizes call recordings locally on your Linux server. It takes jobs from the queue of the **Local Transcription** module, downloads the recording, recognizes it with the model selected in MikoPBX, and sends timestamped segments and technical diagnostics back to the PBX. Recordings never leave your network.

The Docker worker can run at the same time as [Local STT Worker for macOS](miko-ai-worker.md) and the [Windows worker](windows-worker.md): each platform has its own model selected on the **Model marketplace** tab, and each worker receives jobs with the model of its own platform.

The image is published on Docker Hub: [`excla1m/mikopbx-stt-worker`](https://hub.docker.com/r/excla1m/mikopbx-stt-worker). The `latest` tag always points to the latest stable version.

Plain Docker is all you need: the worker starts with a single `docker run` command, with no configuration files.

### Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| OS | 64-bit Linux (x86_64 or arm64) | Ubuntu Server 24.04 LTS or Debian 12 |
| CPU | 4 cores | 8 cores with AVX2 support |
| Memory | 4 GB | 8 GB (required for T-one); 4 GB more with summarization |
| Disk | 30 GB | 50 GB |
| Docker | Docker Engine | latest stable version |
| Network | outbound HTTPS to MikoPBX, Docker Hub and huggingface.co | the same; no inbound ports are needed |
| MikoPBX | 2025.1.1 and a module version with the **Docker** platform on the **Model marketplace** tab | latest module version |

{% hint style="info" %}
On a VMware virtual machine, make sure the CPU compatibility mode (EVC) does not hide AVX2 instructions: without them recognition is several times slower. Step 1 shows how to check.
{% endhint %}

### Models

The model is selected in MikoPBX. The worker downloads it on first start and keeps it in the `mikopbx-stt-models` volume. Every model is pinned to a specific version, and the worker checks the SHA-256 of each file and refuses to load the model on any mismatch.

| Model | Languages | When to choose | Size |
| --- | --- | --- | --- |
| **GigaAM v3** (default) | Russian | Russian calls: best accuracy, punctuation, numerals | 0.9 GB |
| **T-one** | Russian | Russian telephony, no punctuation | 5.6 GB |
| **Whisper Large V3 Turbo** | about 99 languages | Any language and mixed-language calls; the slowest on a CPU | 1.6 GB |
| **Parakeet TDT 0.6B v3** | 25 European | European languages | 2.5 GB |
| **GigaAM Multilingual** | Kazakh, Kyrgyz, Uzbek, Russian, English | Central Asian languages, no punctuation | 0.9 GB |

### Step 1. Prepare the server

Install Docker:

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"      # to run docker without sudo
newgrp docker                        # or log in again
```

{% hint style="info" %}
If `get.docker.com` is not reachable from the server, on Ubuntu and Debian install Docker from the distribution packages: `sudo apt-get install -y docker.io`.
{% endhint %}

Check the installation and the CPU:

```bash
docker version
uname -m                                       # x86_64 or aarch64
grep -o -w avx2 /proc/cpuinfo | head -1        # on x86_64 it must print avx2
```

Check access to MikoPBX, Docker Hub and the model storage:

```bash
curl -skI https://<mikopbx-address> | head -1
curl -sI https://registry-1.docker.io/v2/ | head -1   # a 401 response is fine: the registry is reachable
curl -sI https://huggingface.co | head -1
```

### Step 2. Prepare MikoPBX

1. Open **Modules** → **Local Transcription** → the **Model marketplace** tab.
2. Switch the platform to **Docker**, select a model, for example **GigaAM v3**, and click **Save model**.
3. Go to the **Workers** tab, select the **Docker** platform, and click **Create API key**.
4. Copy the key: it is shown only once and is no longer available after the page is reloaded.

### Step 3. Get the image

```bash
docker pull excla1m/mikopbx-stt-worker:latest
```

Docker picks the server architecture (x86_64 or arm64) automatically. The image takes about 2 GB.

### Step 4. Connect to MikoPBX

Run the setup wizard:

```bash
docker run --rm -it \
  -v mikopbx-stt-data:/data \
  -v mikopbx-stt-models:/models \
  excla1m/mikopbx-stt-worker:latest setup
```

The wizard asks four questions:

1. **MikoPBX address**: `https://<mikopbx-address>` without a path.
2. **Whether to verify the MikoPBX certificate**: press Enter to keep the default answer (no, see the **TLS** section).
3. **Worker key**: paste the key from step 2. The characters are not shown while you type, and that is expected.
4. **Worker name**: how it is shown on the **Workers** tab.

The wizard then checks the connection, registers the worker and saves the settings in the `mikopbx-stt-data` volume. A successful setup looks like this:

```
Local STT Worker Docker 0.1.41 - setup
Settings are saved to /data/config.json in the data volume.

MikoPBX address (https://host[:port]): https://pbx.example.com
Verify the PBX certificate (reject the connection if MikoPBX returns an untrusted one)? [y/N]:
Worker API key (MikoPBX: Local transcription > Workers > Generate key):
Worker name shown in MikoPBX [Docker STT worker]: Docker STT

Connecting to https://pbx.example.com as docker-stt-e2df5337 ...
  OK  ModuleLocalSpeechToText 1.174
  OK  registered as worker #18
  OK  selected model: GigaAM v3
  No NVIDIA GPU: models run on the CPU.

Saved /data/config.json.
TLS verification: disabled (any PBX certificate is accepted)

Next:
  docker compose up -d
  docker compose exec worker local-stt-worker status
```

{% hint style="info" %}
At the end the wizard suggests `docker compose` commands. They are only for a Compose installation; with plain Docker just go on to step 5.
{% endhint %}

The key and the PBX address are kept in the volume, so the start command does not need them. To change the address, key or name, run the wizard again and re-create the container (see **Updating the worker**). The worker UID is kept in the volume and does not change.

<details>

<summary>Non-interactive setup (for scripts)</summary>

Save the key to a file readable by the container user (uid 10001) and pass the answers as flags:

```bash
install -m 600 /dev/null worker.key
nano worker.key                                   # paste the key and save
sudo chown 10001 worker.key

docker run --rm \
  -v mikopbx-stt-data:/data \
  -v mikopbx-stt-models:/models \
  -v "$PWD/worker.key:/run/worker.key:ro" \
  excla1m/mikopbx-stt-worker:latest setup \
  --pbx-url https://<mikopbx-address> \
  --token-file /run/worker.key \
  --name "Docker STT" \
  --yes

sudo rm -f worker.key                             # the key is already saved in the volume
```

</details>

### Step 5. Start

```bash
docker run -d --name mikopbx-stt-worker \
  --restart unless-stopped \
  -v mikopbx-stt-data:/data \
  -v mikopbx-stt-models:/models \
  excla1m/mikopbx-stt-worker:latest
```

What the parameters mean:

| Parameter | Purpose |
| --- | --- |
| `--name mikopbx-stt-worker` | The container name, used to check the status and the log. |
| `--restart unless-stopped` | The worker starts on its own after a server reboot. |
| `-v mikopbx-stt-data:/data` | The volume with the settings, key and worker UID. |
| `-v mikopbx-stt-models:/models` | The volume with the downloaded models. It is kept when the container is removed or updated. |

On first start the worker downloads the model (GigaAM v3 is about 0.9 GB, about 2-3 minutes at 50 Mbit/s) and checks its checksums, then starts taking jobs. While the model is loading, `status` shows `downloading / loading the model`:

```bash
docker exec mikopbx-stt-worker local-stt-worker status
```

```
Worker            Docker STT (docker-stt-e2df5337), version 0.1.41
PBX               https://pbx.example.com
TLS verification  disabled (any PBX certificate is accepted)
State             downloading / loading the model
Model             GigaAM v3
Running since     20s ago
Jobs              0 done (0:00:00 of audio), 0 failed, 0 handed back
Summarization     downloading / verifying Gemma 3 4B
Updated           17s ago
```

{% hint style="info" %}
The download block on the **Workers** tab has a **Linux/macOS (Docker)** switch with a ready `docker run` command: it already contains the PBX address and the key, so you can skip the setup wizard. If you use that command, keep the key: you will need it to re-create the container when updating. All other commands on this page work for that container too, as it is also named `mikopbx-stt-worker`.
{% endhint %}

### Checking that it works

1. On the **Workers** tab in MikoPBX, the worker appears with the **Online** status, its IP address and model.
2. `status` shows `processing a job` or `waiting for jobs` and a growing job counter:

   ```bash
   docker exec mikopbx-stt-worker local-stt-worker status
   ```

   ```
   Worker            Docker STT (docker-stt-e2df5337), version 0.1.41
   PBX               https://pbx.example.com
   TLS verification  disabled (any PBX certificate is accepted)
   State             waiting for jobs
   Model             GigaAM v3
   Engine            GigaAM v3 (onnx-asr) on cpu
   Running since     11m ago
   Jobs              36 done (0:12:08 of audio), 0 failed, 0 handed back
   Last job          #10249 4m ago: 17.828s audio in 2.301s (RTF 0.1291), 4 segments
   Summarization     ready (Gemma 3 4B, llama-server running)
   Summaries         7 done, 0 failed, 0 handed back
   Updated           0s ago
   ```

3. The container log shows every job:

   ```bash
   docker logs -f mikopbx-stt-worker
   ```

   ```
   INFO    local_stt_worker.worker: Model ready in 172.9s
   INFO    local_stt_worker.worker: Claimed job #10284 (call mikopbx-1797259166.11, model istupakov/gigaam-v3-onnx/v3_e2e_rnnt)
   INFO    local_stt_worker.worker: Job #10284: downloaded mikopbx-1797259166.12_2h7m2j.webm (0.1 MB) in 1.5s
   INFO    local_stt_worker.pipeline: left track: 8 segments in 3.8s
   INFO    local_stt_worker.pipeline: right track: 4 segments in 3.6s
   INFO    local_stt_worker.worker: Job #10284 done: 12 segments, language ru, 7.8s for 51.5s of audio (RTF 0.1521)
   ```

   Press **Ctrl+C** to stop watching the log; the worker keeps running.

4. The call card shows the transcript, and its technical information shows the engine, device and processing time.

**RTF** is the ratio of processing time to recording length. For example, RTF 0.1 means a 10-minute call is recognized in one minute.

### Management

| Task | Command |
| --- | --- |
| Status | `docker exec mikopbx-stt-worker local-stt-worker status` |
| Check the connection and key | `docker exec mikopbx-stt-worker local-stt-worker check` |
| Log | `docker logs -f --tail 100 mikopbx-stt-worker` |
| Stop | `docker stop -t 90 mikopbx-stt-worker` |
| Start | `docker start mikopbx-stt-worker` |
| Restart | `docker restart -t 90 mikopbx-stt-worker` |

The `-t 90` option gives the current job up to 90 seconds to finish or return to the MikoPBX queue. New calls wait in the queue meanwhile.

Example `check` output:

```
OK  module 1.174 at https://pbx.example.com, worker UID docker-stt-e2df5337
    TLS verification: disabled (any PBX certificate is accepted)
OK  selected model GigaAM v3 (gigaam, linux)
```

### Configuration with environment variables

Instead of the setup wizard, you can pass the parameters in the start command with `-e` flags, for example `-e PBX_URL=https://<mikopbx-address> -e WORKER_TOKEN=<worker-key>`. A non-empty environment variable always takes precedence over the value saved by the wizard.

With several variables it is handier to save them to a file and pass it with `--env-file`:

```bash
install -m 600 /dev/null ~/mikopbx-stt-worker.env
cat > ~/mikopbx-stt-worker.env <<'EOF'
PBX_URL=https://<mikopbx-address>
WORKER_TOKEN=<worker-key>
WORKER_NAME=Docker STT
EOF

docker run -d --name mikopbx-stt-worker \
  --restart unless-stopped \
  --env-file ~/mikopbx-stt-worker.env \
  -v mikopbx-stt-data:/data \
  -v mikopbx-stt-models:/models \
  excla1m/mikopbx-stt-worker:latest
```

| Variable | Default | Purpose |
| --- | --- | --- |
| `PBX_URL` | - | MikoPBX address: `https://host[:port]`, no path |
| `WORKER_TOKEN` / `WORKER_TOKEN_FILE` | - | Worker key as a string or a path to a file inside the container |
| `WORKER_NAME` | `Docker STT worker` | Name on the **Workers** tab |
| `WORKER_UID` | generated automatically | Permanent identifier; a key is bound to one UID |
| `PBX_TLS_VERIFY` | `false` | `true` rejects an untrusted MikoPBX certificate |
| `PBX_CA_FILE` | - | Additional CA (PEM or DER) when TLS verification is on |
| `POLL_INTERVAL` | `5` | Pause between queue polls when idle, seconds |
| `HEARTBEAT_INTERVAL` | `60` | Job lease renewal interval, seconds |
| `LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING`, `ERROR` |

<details>

<summary>Extra container hardening</summary>

The worker does not need to write outside its volumes or any extra privileges. To restrict the container and the log size, add these flags to the start command:

```bash
docker run -d --name mikopbx-stt-worker \
  --restart unless-stopped \
  --read-only --tmpfs /tmp:size=512m \
  --cap-drop ALL --security-opt no-new-privileges:true \
  --log-opt max-size=20m --log-opt max-file=5 \
  -v mikopbx-stt-data:/data \
  -v mikopbx-stt-models:/models \
  excla1m/mikopbx-stt-worker:latest
```

| Flag | Purpose |
| --- | --- |
| `--read-only`, `--tmpfs /tmp` | The container can write only to its volumes and to the in-memory `/tmp` directory. |
| `--cap-drop ALL`, `no-new-privileges` | The worker runs without privileges as uid 10001. |
| `--log-opt max-size=20m --log-opt max-file=5` | The Docker log takes no more than 100 MB. |

</details>

### Summarization

If **Get call summarization** is on in the module settings, the worker also writes the topic and a short summary of every new call. The **Gemma 3 4B** model runtime is already in the image, so there is nothing extra to install.

* The model, about 2.5 GB, is downloaded in the background into the `mikopbx-stt-models` volume; transcription keeps working meanwhile.
* Summaries are written only when there are no recordings to transcribe. One summary takes about 30-60 seconds on 4 cores.
* While the model is loaded it needs about 3 GB of RAM; plan for **4 GB**. If you limited the container memory with `--memory`, raise the limit by about 4 GB, otherwise summarization will fail.
* `status` shows the summarization state in the `Summarization` line: off, downloading the model with a percentage, ready, summarizing, or the error.

### TLS

Certificate verification is off by default: the worker accepts any MikoPBX certificate (self-signed, issued for another name, or when connecting by IP address), and the traffic is still encrypted. This matches Local STT Worker for macOS.

To reject untrusted certificates, turn verification on in the setup wizard or set `PBX_TLS_VERIFY=true`. The system CA store is used. For your own certificate authority, mount its file into the container, for example `-v /opt/ca.pem:/run/ca.pem:ro`, and set `PBX_CA_FILE=/run/ca.pem`.

### Troubleshooting

| Symptom | Cause and solution |
| --- | --- |
| `status`: `waiting: MikoPBX has a macOS model selected (choose a Linux model)` | An old module version is installed, in which only one platform works at a time. Update **Local Transcription**. |
| `status`: `waiting: update ModuleLocalSpeechToText` | The module version does not support the Linux platform. Update **Local Transcription**. |
| `status`: `waiting: this image cannot run the selected model` | This image version does not support the selected model. Update the image (see **Updating the worker**) or select another model. |
| `MikoPBX rejected the worker key` | The key was deleted, mistyped, or is already bound to another worker. Create a new key on the **Workers** tab and run the setup wizard again. |
| `Setup stopped: cannot reach MikoPBX: PBX request timed out` | The wizard did not get an answer from the PBX in time. Check `curl -skI https://<mikopbx-address>` from the server and run the wizard again. |
| TLS error when connecting | Certificate verification is on, and the MikoPBX certificate is untrusted. Turn verification off or pass your CA. |
| `docker pull` fails with `connection reset` or a timeout | Docker Hub is not reachable. Allow outbound HTTPS to `registry-1.docker.io` and `production.cloudfront.docker.com`, or configure a registry mirror. |
| The model does not download | huggingface.co is not reachable. Allow outbound HTTPS for the server or set up a proxy. |
| Recognition is slow (RTF above 0.3 for GigaAM) | Too few cores or a CPU without AVX2. Add cores to the virtual machine and check the EVC mode. |
| The container is `unhealthy` | The worker loop has not reported for 10 minutes. Check `docker logs --tail 200 mikopbx-stt-worker`. |

### Data and security

| Data | Where it is stored |
| --- | --- |
| Models | volume `mikopbx-stt-models` (`/models`) |
| Settings and key | volume `mikopbx-stt-data`, file `/data/config.json` with mode 600 |
| Worker UID | volume `mikopbx-stt-data`, file `/data/worker_uid` |
| Temporary audio | `/tmp` inside the container, deleted after the job |
| Logs | Docker log |

The worker connects to MikoPBX only with outbound HTTPS requests, receives only the recordings of jobs assigned to it, and does not keep them after processing. The worker key grants access only to the transcription module API.

### Removing

```bash
docker stop -t 90 mikopbx-stt-worker
docker rm mikopbx-stt-worker
docker volume rm mikopbx-stt-data mikopbx-stt-models     # models, settings and UID
docker image rm excla1m/mikopbx-stt-worker:latest
```

Then delete this worker's API key on the **Workers** tab in MikoPBX. If you keep the volumes, a reinstall does not have to download the model again.

### Updating the worker

The models, settings and worker UID live in the `mikopbx-stt-models` and `mikopbx-stt-data` volumes, not in the container itself. So to update, you only replace the container with a new one from a fresh image: the volumes stay in place, and the models are not downloaded again.

1. Pull the new image version:

   ```bash
   docker pull excla1m/mikopbx-stt-worker:latest
   ```

2. Stop and remove the current container. The volumes are not removed:

   ```bash
   docker stop -t 90 mikopbx-stt-worker
   docker rm mikopbx-stt-worker
   ```

3. Start the container with the same command as in step 5:

   ```bash
   docker run -d --name mikopbx-stt-worker \
     --restart unless-stopped \
     -v mikopbx-stt-data:/data \
     -v mikopbx-stt-models:/models \
     excla1m/mikopbx-stt-worker:latest
   ```

   If you started the worker with the command from the MikoPBX interface or with extra flags, repeat that whole command.

4. Check the version and status:

   ```bash
   docker exec mikopbx-stt-worker local-stt-worker status
   ```

   The log shows that the model was taken from the volume instead of being downloaded: it loads in a couple of seconds, and the worker stays the same (the same UID and number on the **Workers** tab):

   ```
   INFO    local_stt_worker: Local STT Worker Docker 0.1.41, worker docker-stt-e2df5337, PBX https://pbx.example.com
   INFO    local_stt_worker.worker: Registered as docker-stt-e2df5337 (worker #18, platform linux)
   INFO    local_stt_worker.summarization: Summary model Gemma 3 4B ready
   INFO    local_stt_worker.engines: Loading GigaAM v3 (istupakov/gigaam-v3-onnx)
   INFO    local_stt_worker.worker: Model ready in 1.6s
   ```

5. Remove the old image so it does not take disk space:

   ```bash
   docker image prune -f
   ```

{% hint style="warning" %}
Do not remove the volumes when updating and do not run `docker volume prune` on them: they hold the downloaded models and the UID the worker key is bound to.
{% endhint %}

To pin a specific version, use a tag such as `excla1m/mikopbx-stt-worker:<version>-cpu` instead of `latest`. The list of versions is on the **Tags** tab on [Docker Hub](https://hub.docker.com/r/excla1m/mikopbx-stt-worker/tags).

<details>

<summary>If the worker was installed with docker compose</summary>

With the previous instructions, the models and settings are kept in the `local-stt-worker_models` and `local-stt-worker_data` volumes. To switch to plain Docker and keep them:

1. In the directory with `compose.yaml`, stop the worker without removing the volumes:

   ```bash
   cd /opt/mikopbx-stt-worker
   docker compose down
   ```

2. Start the container with the old volumes:

   ```bash
   docker run -d --name mikopbx-stt-worker \
     --restart unless-stopped \
     -v local-stt-worker_data:/data \
     -v local-stt-worker_models:/models \
     excla1m/mikopbx-stt-worker:latest
   ```

From then on, use these volume names in every command on this page. If the settings were in a `.env` file, pass it with `--env-file /opt/mikopbx-stt-worker/.env`.

</details>
