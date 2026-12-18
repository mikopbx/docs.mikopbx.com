---
description: >-
  Docker-обработчик для ИИ Супервайзера: установка на Linux-сервер с нуля,
  видеокарта NVIDIA, подключение к MikoPBX, проверка работы, удаление и
  обновление образов без повторной загрузки моделей.
---

# Docker-обработчик (Linux)

**Docker-обработчик** - контейнер для локального ИИ-анализа звонков на вашем Linux-сервере. Он берет задания из очереди модуля **Локальный ИИ Супервайзер**, анализирует расшифровку локальной языковой моделью, определяет эмоции по записи разговора и отправляет результат на станцию. Расшифровки и записи не покидают вашу сеть.

Docker-обработчик - альтернатива приложению [AI Supervisor Worker для macOS](miko-ai-worker.md). Логика анализа у них общая: промпты, схема результата, привязка выводов к репликам расшифровки и критерии качества одинаковые, поэтому результат не зависит от того, какой обработчик взял задание.

Образ опубликован в Docker Hub: [`excla1m/mikopbx-ai-supervisor-worker`](https://hub.docker.com/r/excla1m/mikopbx-ai-supervisor-worker). Тег `latest` всегда указывает на последнюю стабильную версию.

### Как устроен

Обработчик состоит из двух контейнеров, которые запускаются обычными командами `docker run` и общаются через отдельную сеть Docker `ai-supervisor`:

| Контейнер              | Образ                                   | Что делает                                                                                                                       |
| ---------------------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `ai-supervisor-worker` | `excla1m/mikopbx-ai-supervisor-worker`  | Связь с MikoPBX, очередь заданий, подготовка промптов, проверка ответа модели, анализ эмоций по голосу (SenseVoice, на процессоре) |
| `ai-supervisor-ollama` | `ollama/ollama`                         | Локальная языковая модель. Если на сервере есть видеокарта NVIDIA, модель работает на ней                                        |

Обработчик не выбирает звонки и не хранит серверную очередь: какие звонки анализировать, какой моделью и с какими компонентами, решает модуль в MikoPBX.

### Требования

| Компонент  | Минимум                                                                 | Рекомендуется                                                  |
| ---------- | ----------------------------------------------------------------------- | -------------------------------------------------------------- |
| ОС         | 64-битный Linux (x86\_64 или arm64)                                     | Ubuntu Server 24.04 LTS или Debian 12                          |
| Процессор  | 4 ядра с поддержкой AVX2                                                | 6-8 ядер                                                       |
| Память     | 8 ГБ                                                                    | 16 ГБ                                                          |
| Видеокарта | не обязательна                                                          | NVIDIA с 8 ГБ видеопамяти и больше, архитектура Turing или новее |
| Диск       | 40 ГБ                                                                   | 60 ГБ                                                          |
| Docker     | Docker Engine                                                           | последняя стабильная версия                                    |
| MikoPBX    | модуль **Локальный ИИ Супервайзер** с поддержкой worker API v2          | последняя версия модуля                                        |
| Сеть       | исходящий HTTPS до MikoPBX, Docker Hub, registry.ollama.ai и huggingface.co | то же                                                          |

{% hint style="warning" %}
Без видеокарты модель работает на процессоре. Это подходит для небольшого потока звонков на сервере с современным процессором (AVX2, 8 ядер и больше). На старых процессорах без AVX2 анализ одного звонка может не уложиться в отведенное модулем время. Для постоянной работы рекомендуется видеокарта NVIDIA: анализ звонка на ней занимает десятки секунд.
{% endhint %}

### Модели

Модель выбирается в MikoPBX: **Настройки** → **ИИ-анализ**. Каждое задание приходит со своим профилем модели, и обработчик сам скачивает модель в Ollama, если ее еще нет.

| Профиль в MikoPBX                       | Модель Ollama | Размер   | Память (видеокарта или ОЗУ) | Когда выбирать                                   |
| --------------------------------------- | ------------- | -------- | --------------------------- | ------------------------------------------------ |
| **Qwen3.5 4B Q4** (рекомендуется)       | `qwen3.5:4b`  | 3,3 ГБ   | 4-6 ГБ                      | Повседневный анализ звонков, быстрая работа      |
| **Qwen3.5 9B Q4** (повышенное качество) | `qwen3.5:9b`  | 6,6 ГБ   | 8-12 ГБ                     | Сложные и длинные разговоры, нужна видеокарта от 12 ГБ |

Для анализа эмоций по голосу обработчик при первом таком задании скачивает модель **SenseVoice Small** (ONNX, около 240 МБ) в том `ai-supervisor-models` и проверяет контрольную сумму каждого файла.

{% hint style="info" %}
Если модель не помещается в видеопамять целиком, Ollama переносит часть слоев на процессор и анализ замедляется. Проверить размещение можно командой `docker exec ai-supervisor-ollama ollama ps` (см. раздел **Проверка работы**).
{% endhint %}

### Шаг 1. Подготовка сервера

Установите Docker:

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"      # чтобы запускать docker без sudo
newgrp docker                        # или перезайдите в сессию
```

{% hint style="info" %}
Если `get.docker.com` недоступен с сервера, установите Docker из [официального репозитория Docker](https://docs.docker.com/engine/install/ubuntu/) или из пакетов дистрибутива: `sudo apt-get install -y docker.io`.
{% endhint %}

Проверьте установку и процессор:

```bash
docker version
uname -m                                       # x86_64 или aarch64
grep -o -w avx2 /proc/cpuinfo | head -1        # на x86_64 должно вывести avx2
```

Проверьте доступ к MikoPBX и Docker Hub:

```bash
curl -skI https://<адрес-mikopbx> | head -1
curl -sI https://registry-1.docker.io/v2/ | head -1   # ответ 401 - это нормально, реестр доступен
```

### Шаг 2. Видеокарта NVIDIA (необязательно)

Пропустите этот шаг, если видеокарты нет: модель будет работать на процессоре.

1. Установите драйвер NVIDIA 550 или новее. В Ubuntu:

   ```bash
   sudo ubuntu-drivers install
   sudo reboot
   ```

2. Проверьте, что драйвер видит карту:

   ```bash
   nvidia-smi
   ```

3. Установите NVIDIA Container Toolkit, чтобы Docker мог передавать видеокарту контейнерам:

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

4. Проверьте видеокарту внутри контейнера:

   ```bash
   docker run --rm --gpus all ubuntu nvidia-smi
   ```

   Команда должна показать вашу видеокарту, например:

   ```
   NVIDIA GeForce GTX 1080, 8192 MiB
   ```

### Шаг 3. Подготовка MikoPBX

1. Откройте **Модули** → **Локальный ИИ Супервайзер** → **Настройки** → **Обработчики**.
2. Нажмите **Создать ключ доступа**.
3. Скопируйте ключ: он показывается один раз и после обновления страницы больше не будет доступен.
4. В разделе **Настройки** → **ИИ-анализ** проверьте выбранную модель (см. раздел **Модели**).

Если модуль устанавливается впервые, ключ можно создать в мастере настройки на шаге **Локальный воркер**: нажмите **Создать ключ доступа**, а приложение для macOS скачивать не нужно.

{% hint style="info" %}
Для каждого обработчика создавайте отдельный ключ: ключ привязывается к одному обработчику.
{% endhint %}

### Шаг 4. Получение образов

```bash
docker pull excla1m/mikopbx-ai-supervisor-worker:latest
docker pull ollama/ollama:0.34.2
```

Docker сам выберет архитектуру сервера (x86\_64 или arm64). Образ обработчика занимает около 1 ГБ на диске, образ Ollama - около 7-9 ГБ.

### Шаг 5. Запуск Ollama

Создайте сеть, через которую обработчик будет обращаться к Ollama, и запустите контейнер с языковой моделью:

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
Если видеокарты нет, уберите из команды строку `--gpus all \`: модель будет работать на процессоре.
{% endhint %}

| Параметр                                  | Назначение                                                                                 |
| ----------------------------------------- | ------------------------------------------------------------------------------------------ |
| `--network ai-supervisor --network-alias ollama` | Обработчик находит Ollama в сети `ai-supervisor` по имени `ollama`.                 |
| `--gpus all`                              | Передает видеокарту NVIDIA контейнеру Ollama. Обработчику видеокарта не нужна.             |
| `OLLAMA_NUM_PARALLEL=1`                   | Обработчик анализирует по одному звонку, Ollama не делит память между запросами.           |
| `OLLAMA_KEEP_ALIVE=30m`                   | Модель остается загруженной между заданиями и не перечитывается с диска для каждого звонка. |
| `-v ai-supervisor-ollama:/root/.ollama`   | Том со скачанными языковыми моделями. Он сохраняется при удалении и обновлении контейнера. |

Порт Ollama наружу не публикуется: к ней обращается только обработчик по внутренней сети Docker.

### Шаг 6. Подключение к MikoPBX

Запустите мастер настройки:

```bash
docker run --rm -it --network ai-supervisor \
  -v ai-supervisor-data:/data \
  -v ai-supervisor-models:/models \
  excla1m/mikopbx-ai-supervisor-worker:latest setup
```

Мастер задаст несколько вопросов:

1. **Адрес MikoPBX** - `https://<адрес-mikopbx>` без пути.
2. **Проверять ли сертификат MikoPBX** - нажмите Enter, чтобы оставить ответ по умолчанию (нет, см. раздел **TLS**).
3. **Ключ обработчика** - вставьте ключ из шага 3. Символы при вводе не отображаются, так и должно быть.
4. **Имя обработчика** - как он будет показан в разделе **Обработчики**.
5. **Адрес локальной модели** - нажмите Enter, чтобы оставить `http://ollama:11434/v1`.
6. **Модель для подготовки** - модель, которую обработчик скачает до первого задания. Укажите модель профиля, выбранного в MikoPBX: `qwen3.5:4b` или `qwen3.5:9b`.

Затем мастер проверит подключение и сохранит настройки в томе `ai-supervisor-data`. Так выглядит успешная настройка:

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

При первой установке модели в Ollama еще нет, поэтому последняя проверка сообщает `model "qwen3.5:4b" is not installed yet` - это нормально: модель скачается после запуска. Подсказку про `docker compose` в последней строке пропустите и переходите к шагу 7.

Ключ и адрес станции хранятся в томе, поэтому в команде запуска их указывать не нужно. Чтобы изменить адрес, ключ, имя или модель, запустите мастер еще раз и пересоздайте контейнер обработчика (см. раздел **Обновление обработчика**). UID обработчика сохраняется в томе и не меняется.

<details>

<summary>Настройка без вопросов (для скриптов)</summary>

Сохраните ключ в файл, доступный пользователю контейнера (uid 10001), и передайте ответы флагами:

```bash
install -m 600 /dev/null worker.key
nano worker.key                                   # вставьте ключ и сохраните
sudo chown 10001 worker.key

docker run --rm --network ai-supervisor \
  -v ai-supervisor-data:/data \
  -v ai-supervisor-models:/models \
  -v "$PWD/worker.key:/run/worker.key:ro" \
  excla1m/mikopbx-ai-supervisor-worker:latest setup \
  --pbx-url https://<адрес-mikopbx> \
  --token-file /run/worker.key \
  --name "Docker AI worker" \
  --ai-model qwen3.5:4b \
  --yes

sudo rm -f worker.key                             # ключ уже сохранен в томе
```

</details>

### Шаг 7. Запуск обработчика

```bash
docker run -d --name ai-supervisor-worker \
  --restart unless-stopped \
  --network ai-supervisor \
  -v ai-supervisor-data:/data \
  -v ai-supervisor-models:/models \
  excla1m/mikopbx-ai-supervisor-worker:latest
```

| Параметр                          | Назначение                                                                            |
| --------------------------------- | ------------------------------------------------------------------------------------- |
| `--restart unless-stopped`        | Обработчик сам запускается после перезагрузки сервера.                                 |
| `--network ai-supervisor`         | Сеть, в которой обработчик находит Ollama.                                             |
| `-v ai-supervisor-data:/data`     | Том с настройками, ключом и UID обработчика.                                           |
| `-v ai-supervisor-models:/models` | Том с моделью SenseVoice для анализа эмоций по голосу.                                 |

Посмотрите журнал:

```bash
docker logs -f ai-supervisor-worker
```

При первом запуске обработчик регистрируется в MikoPBX и скачивает модель в Ollama (`qwen3.5:4b` - 3,3 ГБ, несколько минут), после чего начинает брать задания. Если для звонка в MikoPBX выбрана другая модель, обработчик скачает и ее, как `qwen3.5:9b` в примере ниже:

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

Чтобы выйти из просмотра журнала, нажмите **Ctrl+C**, обработчик при этом продолжит работать.

### Проверка работы

1. В MikoPBX в разделе **Настройки** → **Обработчики** появился обработчик со статусом **Онлайн** и его IP-адресом.
2. Команда `status` показывает состояние и счетчик заданий:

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

   Пока модель скачивается, в строках `Stage` и `Model` виден процент загрузки, например `Installing model qwen3.5:9b: pulling 02d45dc1cf45 100% (1.3 GB of 5.63 GB)`.

3. Команда `check` проверяет ключ, модель и среду анализа голоса без запуска заданий:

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

4. Если используется видеокарта, проверьте, что модель загружена в нее целиком:

   ```bash
   docker exec ai-supervisor-ollama ollama ps
   ```

   ```
   NAME          ID              SIZE      PROCESSOR    CONTEXT    UNTIL
   qwen3.5:4b    d8b0f5e9760c    3.3 GB    100% GPU     8192       29 minutes from now
   ```

   Значение вида `13%/87% CPU/GPU` означает, что модель не поместилась в видеопамять и часть работы выполняет процессор. Выберите профиль модели меньше или уменьшите размер контекста в MikoPBX. Без видеокарты в этой колонке будет `100% CPU`.

5. В журнале видны задания анализа звонка и анализа эмоций по голосу. При первом задании по голосу обработчик скачивает модель SenseVoice:

   ```
   INFO [ai-worker] Claimed AI job #1565 call=mikopbx-1792728833.20 model=qwen3.5:4b
   INFO [ai-worker] Submitted AI result for job #1565
   INFO [ai-worker] Claimed Voice Acoustic Emotion job #1567 call=mikopbx-1792739827.22 model=auto
   INFO [voice-analytics] Acoustic model SenseVoice Small (ONNX) is missing. Downloading it before acoustic patch.
   INFO [voice-model] SenseVoice Small (ONNX): ready
   INFO [voice-analytics] Submitted acoustic voice result for job #1567
   ```

6. В карточке звонка появились сводка, оценки и, если компонент включен, эмоции по голосу.

На видеокарте анализ звонка моделью `qwen3.5:4b` обычно занимает 30-60 секунд, анализ эмоций по голосу - 5-20 секунд.

### Управление

| Задача                               | Команда                                                          |
| ------------------------------------ | ---------------------------------------------------------------- |
| Состояние                            | `docker exec ai-supervisor-worker ai-supervisor-worker status`   |
| Проверить подключение, ключ и модель | `docker exec ai-supervisor-worker ai-supervisor-worker check`    |
| Версия                               | `docker exec ai-supervisor-worker ai-supervisor-worker version`  |
| Журнал обработчика                   | `docker logs -f --tail 100 ai-supervisor-worker`                 |
| Загруженные модели                   | `docker exec ai-supervisor-ollama ollama ps`                     |
| Остановить                           | `docker stop -t 90 ai-supervisor-worker ai-supervisor-ollama`    |
| Запустить                            | `docker start ai-supervisor-ollama ai-supervisor-worker`         |
| Перезапустить обработчик             | `docker restart -t 90 ai-supervisor-worker`                      |

Параметр `-t 90` дает текущему заданию до 90 секунд, чтобы завершиться или вернуться в очередь MikoPBX. Новые звонки в это время ждут в очереди.

### Настройка через переменные окружения

Вместо мастера настройки параметры можно передать в команде запуска обработчика флагами `-e`, например `-e PBX_URL=https://<адрес-mikopbx> -e WORKER_TOKEN=<ключ-обработчика>`. Непустая переменная окружения всегда важнее значения, сохраненного мастером.

Если переменных несколько, удобнее сохранить их в файл и передать его флагом `--env-file`:

```bash
install -m 600 /dev/null ~/ai-supervisor-worker.env
cat > ~/ai-supervisor-worker.env <<'EOF'
PBX_URL=https://<адрес-mikopbx>
WORKER_TOKEN=<ключ-обработчика>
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

| Переменная                           | По умолчанию                       | Назначение                                                                                   |
| ------------------------------------ | ---------------------------------- | -------------------------------------------------------------------------------------------- |
| `PBX_URL`                            | -                                  | Адрес MikoPBX: `https://host[:port]`, без пути                                               |
| `WORKER_TOKEN` / `WORKER_TOKEN_FILE` | -                                  | Ключ обработчика строкой или путь к файлу внутри контейнера                                  |
| `WORKER_NAME`                        | `Docker AI worker`                 | Имя в разделе **Обработчики**                                                                |
| `WORKER_UID`                         | создается автоматически            | Постоянный идентификатор; ключ привязывается к одному UID                                    |
| `PBX_TLS_VERIFY`                     | `false`                            | `true` - отклонять недоверенный сертификат MikoPBX                                           |
| `PBX_CA_FILE`                        | -                                  | Дополнительный CA (PEM или DER) при включенной проверке TLS                                  |
| `AI_BASE_URL`                        | `http://ollama:11434/v1`           | Адрес локальной модели: Ollama или OpenAI-совместимый сервер                                 |
| `AI_MODEL`                           | `qwen3.5:4b`                       | Модель, которую обработчик скачивает до первого задания. Модель для анализа выбирается в MikoPBX |
| `AI_TIMEOUT`                         | `300`                              | Ограничение одного запроса к модели, секунд (профиль в MikoPBX может его изменить)          |
| `POLL_INTERVAL`                      | `15`                               | Пауза между опросами очереди в простое, секунд                                               |
| `HEARTBEAT_INTERVAL`                 | `60`                               | Интервал продления аренды задания, секунд                                                    |
| `API_TIMEOUT`                        | `30`                               | Ограничение одного запроса к MikoPBX, секунд                                                 |
| `ACOUSTIC_TIMEOUT`                   | `60`                               | Ограничение анализа эмоций по голосу для одного звонка, секунд                               |
| `ONNX_THREADS`                       | `0`                                | Потоки процессора для анализа голоса, `0` - все ядра                                         |
| `LOG_LEVEL`                          | `INFO`                             | `DEBUG`, `INFO`, `WARNING`, `ERROR`                                                          |

{% hint style="info" %}
`AI_MODEL` необязательна: если в MikoPBX выбрана другая модель, обработчик скачает ее при первом задании. Переменная нужна, чтобы подготовить модель заранее и первое задание не ждало загрузки нескольких гигабайт.
{% endhint %}

<details>

<summary>Дополнительная защита контейнера обработчика</summary>

Обработчику не нужны права на запись вне томов и дополнительные привилегии. Если вы хотите ограничить контейнер и размер журнала, добавьте эти флаги в команду запуска:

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

| Флаг                                          | Назначение                                                                    |
| --------------------------------------------- | ----------------------------------------------------------------------------- |
| `--read-only`, `--tmpfs /tmp`                 | Контейнер может писать только в тома и во временный каталог `/tmp` в памяти.  |
| `--cap-drop ALL`, `no-new-privileges`         | Обработчик работает без привилегий от пользователя с uid 10001.               |
| `--log-opt max-size=20m --log-opt max-file=5` | Журнал Docker занимает не больше 100 МБ.                                      |

</details>

### Другой сервер с моделью

Если языковая модель уже работает на другом сервере (Ollama, vLLM, LM Studio или другой OpenAI-совместимый сервер), контейнер Ollama и сеть `ai-supervisor` не нужны. Запустите только обработчик и укажите адрес сервера:

```bash
docker run -d --name ai-supervisor-worker \
  --restart unless-stopped \
  -e AI_BASE_URL=http://<адрес-сервера>:11434/v1 \
  -v ai-supervisor-data:/data \
  -v ai-supervisor-models:/models \
  excla1m/mikopbx-ai-supervisor-worker:latest
```

В мастере настройки в этом случае тоже укажите адрес сервера вместо `http://ollama:11434/v1`. Модель для каждого задания по-прежнему выбирается в MikoPBX, поэтому она должна быть доступна на этом сервере.

### TLS

Проверка сертификата по умолчанию выключена: обработчик принимает любой сертификат MikoPBX (самоподписанный, выпущенный на другое имя, при обращении по IP), трафик при этом все равно шифруется. Это поведение совпадает с AI Supervisor Worker для macOS.

Чтобы отклонять недоверенные сертификаты, включите проверку в мастере настройки или задайте `PBX_TLS_VERIFY=true`. Используется системное хранилище CA. Для собственного центра сертификации подключите файл в контейнер, например `-v /opt/ca.pem:/run/ca.pem:ro`, и укажите `PBX_CA_FILE=/run/ca.pem`.

### Диагностика проблем

| Симптом                                                                    | Причина и решение                                                                                                                                                 |
| -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `status`: `update required (module or worker)`                             | Версия модуля и обработчика не совместимы. Обновите **Локальный ИИ Супервайзер** или образ обработчика (см. раздел **Обновление обработчика**). Обработчик повторяет проверку каждые 15 минут. |
| `status`: `the PBX rejected the worker key`                                | Ключ удален, введен с ошибкой или уже привязан к другому обработчику. Создайте новый ключ в разделе **Обработчики** и запустите мастер настройки еще раз.          |
| `status`: `PBX unreachable, waiting to retry`                              | Нет связи с MikoPBX. Проверьте `curl -skI https://<адрес-mikopbx>` с сервера. Обработчик сам повторяет подключение с растущим интервалом до 30 минут.              |
| `check`: `Local AI endpoint is unavailable: Could not resolve host: ollama` | Контейнер обработчика запущен без `--network ai-supervisor` или Ollama запущена без `--network-alias ollama`. Пересоздайте контейнер с этими параметрами.         |
| `could not select device driver "nvidia"` при запуске Ollama               | Не установлен NVIDIA Container Toolkit или Docker не перезапущен после его настройки. Повторите шаг 2.                                                            |
| `ollama ps` показывает `100% CPU` при наличии видеокарты                   | Контейнер Ollama запущен без `--gpus all`. Пересоздайте его с этим параметром и проверьте команду `docker run --rm --gpus all ubuntu nvidia-smi`.                 |
| `ollama ps` показывает `CPU/GPU`, анализ медленный                         | Модель не помещается в видеопамять. Выберите профиль **Qwen3.5 4B Q4** или уменьшите размер контекста в MikoPBX.                                                 |
| Задания завершаются по тайм-ауту                                           | Модель работает слишком медленно, обычно на процессоре без видеокарты. Используйте видеокарту или сервер с более быстрым процессором.                             |
| Модель не скачивается                                                      | Нет доступа к registry.ollama.ai. Откройте исходящий HTTPS для сервера или прокси.                                                                                |
| Не скачивается модель SenseVoice                                           | Нет доступа к huggingface.co. Откройте исходящий HTTPS для сервера или прокси.                                                                                    |
| `docker pull` завершается ошибкой `connection reset` или по тайм-ауту      | Нет доступа к Docker Hub. Откройте исходящий HTTPS до `registry-1.docker.io` и `production.cloudfront.docker.com` или настройте зеркало реестра.                  |
| Ошибка TLS при подключении                                                 | Включена проверка сертификата, а сертификат MikoPBX недоверенный. Выключите проверку или передайте свой CA.                                                       |
| Контейнер `unhealthy`                                                      | Цикл обработчика не отчитывался 10 минут. Посмотрите `docker logs --tail 200 ai-supervisor-worker`.                                                               |

### Данные и безопасность

| Данные             | Где хранятся                                                     |
| ------------------ | ---------------------------------------------------------------- |
| Языковые модели    | том `ai-supervisor-ollama`                                       |
| Модель SenseVoice  | том `ai-supervisor-models` (`/models`)                           |
| Настройки и ключ   | том `ai-supervisor-data`, файл `/data/config.json` с правами 600 |
| UID обработчика    | том `ai-supervisor-data`, файл `/data/worker_uid`                |
| Журналы            | журнал Docker и файл в `/data/logs`                              |
| Временные записи   | том `ai-supervisor-data`, удаляются после задания                |

Обработчик подключается к MikoPBX только исходящими HTTPS-запросами, получает расшифровки и записи только назначенных ему заданий и не хранит их после обработки. Языковая модель работает внутри вашей сети и не отправляет данные во внешние сервисы. Ключ обработчика дает доступ только к API модуля ИИ Супервайзера.

### Удаление

```bash
docker stop -t 90 ai-supervisor-worker ai-supervisor-ollama
docker rm ai-supervisor-worker ai-supervisor-ollama
docker network rm ai-supervisor
docker volume rm ai-supervisor-data ai-supervisor-models ai-supervisor-ollama   # модели, настройки и UID
docker image rm excla1m/mikopbx-ai-supervisor-worker:latest ollama/ollama:0.34.2
```

Затем в MikoPBX в разделе **Обработчики** удалите ключ доступа этого обработчика. Если тома не удалять, при повторной установке модели не придется скачивать заново.

### Обновление обработчика

Языковые модели, модель SenseVoice, настройки и UID обработчика хранятся не в контейнерах, а в томах `ai-supervisor-ollama`, `ai-supervisor-models` и `ai-supervisor-data`. Поэтому для обновления достаточно заменить контейнер на новый из свежего образа: тома остаются на месте, и модели не скачиваются заново.

#### Обновление обработчика

1. Скачайте новую версию образа:

   ```bash
   docker pull excla1m/mikopbx-ai-supervisor-worker:latest
   ```

2. Остановите и удалите текущий контейнер обработчика. Тома при этом не удаляются, контейнер Ollama продолжает работать:

   ```bash
   docker stop -t 90 ai-supervisor-worker
   docker rm ai-supervisor-worker
   ```

3. Запустите обработчик той же командой, что и в шаге 7:

   ```bash
   docker run -d --name ai-supervisor-worker \
     --restart unless-stopped \
     --network ai-supervisor \
     -v ai-supervisor-data:/data \
     -v ai-supervisor-models:/models \
     excla1m/mikopbx-ai-supervisor-worker:latest
   ```

   Если вы запускали обработчик с дополнительными флагами (`--env-file`, `-e AI_BASE_URL` и другими), повторите ту же команду целиком.

4. Проверьте версию и подключение:

   ```bash
   docker exec ai-supervisor-worker ai-supervisor-worker version
   docker exec ai-supervisor-worker ai-supervisor-worker check
   ```

   ```
   ai-supervisor-worker 0.1.27, ONNX Runtime 1.29.0
   ```

   В журнале видно, что обработчик остался тем же (тот же UID), а модель уже есть в Ollama и не скачивается заново:

   ```
   INFO [worker] AI Supervisor Worker 0.1.27 (linux) starting as Docker AI worker [ai-docker-51f331225c254d6f]
   INFO [ai-worker] Registered AI worker (server id 9), server poll interval 15.0s
   INFO [ai-model] Local AI endpoint is reachable and model "qwen3.5:4b" is installed.
   INFO [ai-worker] Claimed AI job #2340 call=mikopbx-1797258783.5 model=qwen3.5:9b
   INFO [ai-model] Local AI endpoint is reachable and model "qwen3.5:9b" is installed.
   ```

5. Удалите старый образ, чтобы он не занимал место на диске:

   ```bash
   docker image prune -f
   ```

#### Обновление Ollama

Образ Ollama закреплен на конкретной версии. Чтобы перейти на новую, повторите те же шаги для контейнера `ai-supervisor-ollama`, указав новый тег вместо `0.34.2`:

```bash
docker pull ollama/ollama:<новая-версия>
docker stop ai-supervisor-ollama
docker rm ai-supervisor-ollama

docker run -d --name ai-supervisor-ollama \
  --restart unless-stopped \
  --network ai-supervisor --network-alias ollama \
  --gpus all \
  -e OLLAMA_NUM_PARALLEL=1 \
  -e OLLAMA_KEEP_ALIVE=30m \
  -v ai-supervisor-ollama:/root/.ollama \
  ollama/ollama:<новая-версия>
```

Скачанные языковые модели хранятся в томе `ai-supervisor-ollama` и сразу доступны новой версии: проверьте это командой `docker exec ai-supervisor-ollama ollama list`. Если в момент перезапуска Ollama обработчик анализировал звонок, задание вернется в очередь MikoPBX без потери попытки (в журнале будет строка `Released AI job ... lease without consuming an attempt`) и будет выполнено заново.

{% hint style="warning" %}
Не удаляйте тома при обновлении и не добавляйте их в `docker volume prune`: в них хранятся скачанные модели и UID, к которому привязан ключ обработчика.
{% endhint %}

Чтобы закрепить конкретную версию обработчика, вместо `latest` укажите тег вида `excla1m/mikopbx-ai-supervisor-worker:<версия>-cpu`, например `0.1.27-cpu`. Список версий есть на вкладке **Tags** в [Docker Hub](https://hub.docker.com/r/excla1m/mikopbx-ai-supervisor-worker/tags).

{% hint style="info" %}
Суффикс `cpu` относится к самому обработчику: ему видеокарта не нужна. Видеокарту использует контейнер Ollama, поэтому тот же образ работает и на серверах с NVIDIA.
{% endhint %}

<details>

<summary>Если обработчик был установлен через docker compose</summary>

При установке по прежней инструкции модели и настройки хранятся в томах `ai-supervisor-worker_data`, `ai-supervisor-worker_models` и `ai-supervisor-worker_ollama`. Чтобы перейти на запуск через обычный Docker и сохранить их:

1. В каталоге с `compose.yaml` остановите контейнеры без удаления томов:

   ```bash
   cd /opt/mikopbx-ai-supervisor-worker
   docker compose down
   ```

2. Выполните шаги 5 и 7 этой инструкции (сеть, Ollama и обработчик), заменив имена томов:

   * `ai-supervisor-ollama` → `ai-supervisor-worker_ollama`
   * `ai-supervisor-data` → `ai-supervisor-worker_data`
   * `ai-supervisor-models` → `ai-supervisor-worker_models`

Мастер настройки запускать не нужно: настройки уже есть в томе. Дальше используйте эти имена томов во всех командах на этой странице. Если настройки задавались в файле `.env`, передайте его флагом `--env-file /opt/mikopbx-ai-supervisor-worker/.env`.

</details>
