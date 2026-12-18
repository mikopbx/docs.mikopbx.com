---
description: >-
  Docker-обработчик для локальной транскрибации: установка на Linux-сервер с
  нуля, подключение к MikoPBX, проверка работы, удаление и обновление образа без
  повторной загрузки моделей.
---

# Подключение Docker-обработчика

**Docker-обработчик** - контейнер для локального распознавания записей звонков на вашем Linux-сервере. Он берет задания из очереди модуля **Локальная транскрибация**, скачивает запись, распознает ее выбранной в MikoPBX моделью и отправляет на станцию сегменты с таймкодами и техническую диагностику. Записи не покидают вашу сеть.

Docker-обработчик может работать одновременно с [Local STT Worker для macOS](miko-ai-worker.md) и [Windows-обработчиком](windows-worker.md): у каждой платформы своя модель, выбранная на вкладке **Каталог моделей**, и каждый обработчик получает задания с моделью своей платформы.

Образ опубликован в Docker Hub: [`excla1m/mikopbx-stt-worker`](https://hub.docker.com/r/excla1m/mikopbx-stt-worker). Тег `latest` всегда указывает на последнюю стабильную версию.

Для работы достаточно обычного Docker: обработчик запускается одной командой `docker run`, отдельные файлы конфигурации не нужны.

### Требования

| Компонент | Минимум                                                 | Рекомендуется                                           |
| --------- | ------------------------------------------------------- | ------------------------------------------------------- |
| ОС        | 64-битный Linux (x86\_64 или arm64)                     | Ubuntu Server 24.04 LTS или Debian 12                   |
| Процессор | 4 ядра                                                  | 8 ядер с поддержкой AVX2                                |
| Память    | 4 ГБ                                                    | 8 ГБ (нужно для T-one); с суммаризацией - еще 4 ГБ      |
| Диск      | 30 ГБ                                                   | 50 ГБ                                                   |
| Docker    | Docker Engine                                           | последняя стабильная версия                             |
| Сеть      | исходящий HTTPS до MikoPBX, Docker Hub и huggingface.co | то же; входящие порты не нужны                          |
| MikoPBX   | 2025.1.1, модуль **Локальная транскрибация** с платформой **Docker** в каталоге моделей | последняя версия модуля |

{% hint style="info" %}
На виртуальной машине VMware проверьте, что режим совместимости процессора (EVC) не скрывает инструкции AVX2: без них распознавание работает в несколько раз медленнее. Проверка показана в шаге 1.
{% endhint %}

### Модели

Модель выбирается в MikoPBX, обработчик скачивает ее при первом запуске и хранит в томе `mikopbx-stt-models`. Каждая модель закреплена на конкретной версии, а обработчик сверяет SHA-256 каждого файла и не загружает модель при расхождении.

| Модель                       | Языки                                                 | Когда выбирать                                         | Размер |
| ---------------------------- | ----------------------------------------------------- | ------------------------------------------------------ | ------ |
| **GigaAM v3** (по умолчанию) | русский                                               | Русские звонки: лучшая точность, пунктуация, цифры     | 0,9 ГБ |
| **T-one**                    | русский                                               | Русская телефония, без пунктуации                      | 5,6 ГБ |
| **Whisper Large V3 Turbo**   | около 99 языков                                       | Любые языки и смешанные звонки; самая медленная на CPU | 1,6 ГБ |
| **Parakeet TDT 0.6B v3**     | 25 европейских                                        | Европейские языки                                      | 2,5 ГБ |
| **GigaAM Multilingual**      | казахский, киргизский, узбекский, русский, английский | Языки Средней Азии, без пунктуации                     | 0,9 ГБ |

### Шаг 1. Подготовка сервера

Установите Docker:

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"      # чтобы запускать docker без sudo
newgrp docker                        # или перезайдите в сессию
```

{% hint style="info" %}
Если `get.docker.com` недоступен с сервера, в Ubuntu и Debian установите Docker из пакетов дистрибутива: `sudo apt-get install -y docker.io`.
{% endhint %}

Проверьте установку и процессор:

```bash
docker version
uname -m                                       # x86_64 или aarch64
grep -o -w avx2 /proc/cpuinfo | head -1        # на x86_64 должно вывести avx2
```

Проверьте доступ к MikoPBX, Docker Hub и хранилищу моделей:

```bash
curl -skI https://<адрес-mikopbx> | head -1
curl -sI https://registry-1.docker.io/v2/ | head -1   # ответ 401 - это нормально, реестр доступен
curl -sI https://huggingface.co | head -1
```

### Шаг 2. Подготовка MikoPBX

1. Откройте **Модули** → **Локальная транскрибация** → вкладка **Каталог моделей**.
2. Переключите платформу на **Docker**, выберите модель, например **GigaAM v3**, и нажмите **Сохранить модель**.
3. Перейдите на вкладку **Обработчики**, выберите платформу **Docker** и нажмите **Создать ключ доступа**.
4. Скопируйте ключ: он показывается один раз и после обновления страницы больше не будет доступен.

<figure><img src="../../../.gitbook/assets/0910DockerConnection.png" alt=""><figcaption><p>Создание ключа доступа для обработчика</p></figcaption></figure>

### Шаг 3. Получение образа

```bash
docker pull excla1m/mikopbx-stt-worker:latest
```

Docker сам выберет архитектуру сервера (x86\_64 или arm64). Образ занимает около 2 ГБ.

### Шаг 4. Подключение к MikoPBX

Запустите мастер настройки:

```bash
docker run --rm -it \
  -v mikopbx-stt-data:/data \
  -v mikopbx-stt-models:/models \
  excla1m/mikopbx-stt-worker:latest setup
```

Мастер задаст четыре вопроса:

1. **Адрес MikoPBX** - `https://<адрес-mikopbx>` без пути.
2. **Проверять ли сертификат MikoPBX** - нажмите Enter, чтобы оставить ответ по умолчанию (нет, см. раздел **TLS**).
3. **Ключ обработчика** - вставьте ключ из шага 2. Символы при вводе не отображаются, так и должно быть.
4. **Имя обработчика** - как он будет показан на вкладке **Обработчики**.

Затем мастер проверит подключение, зарегистрирует обработчик и сохранит настройки в томе `mikopbx-stt-data`. Так выглядит успешная настройка:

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
В конце мастер предлагает команды `docker compose`. Они нужны только для установки через Compose, при запуске через обычный Docker просто переходите к шагу 5.
{% endhint %}

Ключ и адрес станции хранятся в томе, поэтому в команде запуска их указывать не нужно. Чтобы изменить адрес, ключ или имя, запустите мастер еще раз и пересоздайте контейнер (см. раздел **Обновление обработчика**). UID обработчика сохраняется в томе и не меняется.

<details>

<summary>Настройка без вопросов (для скриптов)</summary>

Сохраните ключ в файл, доступный пользователю контейнера (uid 10001), и передайте ответы флагами:

```bash
install -m 600 /dev/null worker.key
nano worker.key                                   # вставьте ключ и сохраните
sudo chown 10001 worker.key

docker run --rm \
  -v mikopbx-stt-data:/data \
  -v mikopbx-stt-models:/models \
  -v "$PWD/worker.key:/run/worker.key:ro" \
  excla1m/mikopbx-stt-worker:latest setup \
  --pbx-url https://<адрес-mikopbx> \
  --token-file /run/worker.key \
  --name "Docker STT" \
  --yes

sudo rm -f worker.key                             # ключ уже сохранен в томе
```

</details>

### Шаг 5. Запуск

```bash
docker run -d --name mikopbx-stt-worker \
  --restart unless-stopped \
  -v mikopbx-stt-data:/data \
  -v mikopbx-stt-models:/models \
  excla1m/mikopbx-stt-worker:latest
```

Что означают параметры:

| Параметр                      | Назначение                                                                                         |
| ----------------------------- | -------------------------------------------------------------------------------------------------- |
| `--name mikopbx-stt-worker`   | Имя контейнера, по нему удобно смотреть состояние и журнал.                                         |
| `--restart unless-stopped`    | Обработчик сам запускается после перезагрузки сервера.                                              |
| `-v mikopbx-stt-data:/data`   | Том с настройками, ключом и UID обработчика.                                                        |
| `-v mikopbx-stt-models:/models` | Том со скачанными моделями. Он сохраняется при удалении и обновлении контейнера.                  |

При первом запуске обработчик скачивает модель (GigaAM v3 - около 0,9 ГБ, около 2-3 минут при скорости 50 Мбит/с) и проверяет ее контрольные суммы, после чего начинает брать задания. Пока модель загружается, команда `status` показывает `downloading / loading the model`:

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
На вкладке **Обработчики** в блоке загрузки есть переключатель **Docker** с готовой командой `docker run`: в ней уже указаны адрес станции и ключ, поэтому мастер настройки можно не запускать. Если вы воспользовались этой командой, сохраните ключ: он понадобится, чтобы пересоздать контейнер при обновлении. Остальные команды на этой странице подходят и для такого контейнера, его имя тоже `mikopbx-stt-worker`.
{% endhint %}

### Проверка работы

1. В MikoPBX на вкладке **Обработчики** появился обработчик со статусом **Онлайн**, его IP и модель.
2. Команда `status` показывает `processing a job` или `waiting for jobs` и растущий счетчик заданий:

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

3. В журнале контейнера видно каждое задание:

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

   Чтобы выйти из просмотра журнала, нажмите **Ctrl+C**, обработчик при этом продолжит работать.

4. В карточке звонка появилась расшифровка, а в ее технической информации - движок, устройство и время обработки.

**RTF** - отношение времени обработки к длительности записи. Например, RTF 0,1 означает, что 10-минутный звонок распознается за минуту.

### Управление

| Задача                       | Команда                                                   |
| ---------------------------- | --------------------------------------------------------- |
| Состояние                    | `docker exec mikopbx-stt-worker local-stt-worker status`  |
| Проверить подключение и ключ | `docker exec mikopbx-stt-worker local-stt-worker check`   |
| Журнал                       | `docker logs -f --tail 100 mikopbx-stt-worker`            |
| Остановить                   | `docker stop -t 90 mikopbx-stt-worker`                    |
| Запустить                    | `docker start mikopbx-stt-worker`                         |
| Перезапустить                | `docker restart -t 90 mikopbx-stt-worker`                 |

Параметр `-t 90` дает текущему заданию до 90 секунд, чтобы завершиться или вернуться в очередь MikoPBX. Новые звонки в это время ждут в очереди.

Пример вывода `check`:

```
OK  module 1.174 at https://pbx.example.com, worker UID docker-stt-e2df5337
    TLS verification: disabled (any PBX certificate is accepted)
OK  selected model GigaAM v3 (gigaam, linux)
```

### Настройка через переменные окружения

Вместо мастера настройки параметры можно передать в команде запуска флагами `-e`, например `-e PBX_URL=https://<адрес-mikopbx> -e WORKER_TOKEN=<ключ-обработчика>`. Непустая переменная окружения всегда важнее значения, сохраненного мастером.

Если переменных несколько, удобнее сохранить их в файл и передать его флагом `--env-file`:

```bash
install -m 600 /dev/null ~/mikopbx-stt-worker.env
cat > ~/mikopbx-stt-worker.env <<'EOF'
PBX_URL=https://<адрес-mikopbx>
WORKER_TOKEN=<ключ-обработчика>
WORKER_NAME=Docker STT
EOF

docker run -d --name mikopbx-stt-worker \
  --restart unless-stopped \
  --env-file ~/mikopbx-stt-worker.env \
  -v mikopbx-stt-data:/data \
  -v mikopbx-stt-models:/models \
  excla1m/mikopbx-stt-worker:latest
```

| Переменная                           | По умолчанию            | Назначение                                                  |
| ------------------------------------ | ----------------------- | ----------------------------------------------------------- |
| `PBX_URL`                            | -                       | Адрес MikoPBX: `https://host[:port]`, без пути              |
| `WORKER_TOKEN` / `WORKER_TOKEN_FILE` | -                       | Ключ обработчика строкой или путь к файлу внутри контейнера |
| `WORKER_NAME`                        | `Docker STT worker`     | Имя на вкладке **Обработчики**                              |
| `WORKER_UID`                         | создается автоматически | Постоянный идентификатор; ключ привязывается к одному UID   |
| `PBX_TLS_VERIFY`                     | `false`                 | `true` - отклонять недоверенный сертификат MikoPBX          |
| `PBX_CA_FILE`                        | -                       | Дополнительный CA (PEM или DER) при включенной проверке TLS |
| `POLL_INTERVAL`                      | `5`                     | Пауза между опросами очереди в простое, секунд              |
| `HEARTBEAT_INTERVAL`                 | `60`                    | Интервал продления аренды задания, секунд                   |
| `LOG_LEVEL`                          | `INFO`                  | `DEBUG`, `INFO`, `WARNING`, `ERROR`                         |

<details>

<summary>Дополнительная защита контейнера</summary>

Обработчику не нужны права на запись вне томов и дополнительные привилегии. Если вы хотите ограничить контейнер и размер журнала, добавьте эти флаги в команду запуска:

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

| Флаг                                         | Назначение                                                                                                    |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `--read-only`, `--tmpfs /tmp`                | Контейнер может писать только в тома и во временный каталог `/tmp` в памяти.                                  |
| `--cap-drop ALL`, `no-new-privileges`        | Обработчик работает без привилегий от пользователя с uid 10001.                                               |
| `--log-opt max-size=20m --log-opt max-file=5` | Журнал Docker занимает не больше 100 МБ.                                                                     |

</details>

### Суммаризация

Если в настройках модуля включено **Получать суммаризацию звонка**, обработчик дополнительно составляет для каждого нового звонка тему и краткое содержание. Модель **Gemma 3 4B** и программа для ее запуска уже входят в образ, отдельно ничего устанавливать не нужно.

* Модель размером около 2,5 ГБ скачивается в фоне в том `mikopbx-stt-models`, распознавание в это время продолжается.
* Суммаризация выполняется, только когда нет записей для распознавания. Одна суммаризация занимает около 30-60 секунд на 4 ядрах.
* Пока модель загружена, ей нужно около 3 ГБ оперативной памяти; закладывайте **4 ГБ**. Если вы ограничили память контейнера флагом `--memory`, увеличьте лимит примерно на 4 ГБ, иначе суммаризация будет завершаться ошибкой.
* `status` показывает состояние суммаризации в строке `Summarization`: выключена, загрузка модели с процентом, готова, выполняется или ошибка.

### TLS

Проверка сертификата по умолчанию выключена: обработчик принимает любой сертификат MikoPBX (самоподписанный, выпущенный на другое имя, при обращении по IP), трафик при этом все равно шифруется. Это поведение совпадает с Local STT Worker для macOS.

Чтобы отклонять недоверенные сертификаты, включите проверку в мастере настройки или задайте `PBX_TLS_VERIFY=true`. Используется системное хранилище CA. Для собственного центра сертификации подключите файл в контейнер, например `-v /opt/ca.pem:/run/ca.pem:ro`, и укажите `PBX_CA_FILE=/run/ca.pem`.

### Диагностика проблем

| Симптом                                                                        | Причина и решение                                                                                                                                 |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `status`: `waiting: MikoPBX has a macOS model selected (choose a Linux model)` | Установлена старая версия модуля, в которой одновременно работает только одна платформа. Обновите **Локальную транскрибацию**.                    |
| `status`: `waiting: update ModuleLocalSpeechToText`                            | Версия модуля не поддерживает платформу Linux. Обновите **Локальную транскрибацию**.                                                              |
| `status`: `waiting: this image cannot run the selected model`                  | Выбранная модель не поддерживается этой версией образа. Обновите образ (см. раздел **Обновление обработчика**) или выберите другую модель.          |
| `MikoPBX rejected the worker key`                                              | Ключ удален, введен с ошибкой или уже привязан к другому обработчику. Создайте новый ключ на вкладке **Обработчики** и запустите мастер настройки еще раз. |
| `Setup stopped: cannot reach MikoPBX: PBX request timed out`                   | Мастер не дождался ответа станции. Проверьте `curl -skI https://<адрес-mikopbx>` с сервера и запустите мастер еще раз.                            |
| Ошибка TLS при подключении                                                     | Включена проверка сертификата, а сертификат MikoPBX недоверенный. Выключите проверку или передайте свой CA.                                       |
| `docker pull` завершается ошибкой `connection reset` или по тайм-ауту          | Нет доступа к Docker Hub. Откройте исходящий HTTPS до `registry-1.docker.io` и `production.cloudfront.docker.com` или настройте зеркало реестра.  |
| Модель не скачивается                                                          | Нет доступа к huggingface.co. Откройте исходящий HTTPS для сервера или прокси.                                                                    |
| Распознавание медленное (RTF больше 0,3 для GigaAM)                            | Мало ядер или процессор без AVX2. Добавьте ядра виртуальной машине и проверьте режим EVC.                                                         |
| Контейнер `unhealthy`                                                          | Цикл обработчика не отчитывался 10 минут. Посмотрите `docker logs --tail 200 mikopbx-stt-worker`.                                                 |

### Данные и безопасность

| Данные           | Где хранятся                                                   |
| ---------------- | -------------------------------------------------------------- |
| Модели           | том `mikopbx-stt-models` (`/models`)                           |
| Настройки и ключ | том `mikopbx-stt-data`, файл `/data/config.json` с правами 600 |
| UID обработчика  | том `mikopbx-stt-data`, файл `/data/worker_uid`                |
| Временное аудио  | `/tmp` внутри контейнера, удаляется после задания              |
| Журналы          | журнал Docker                                                  |

Обработчик подключается к MikoPBX только исходящими HTTPS-запросами, получает записи только назначенных ему заданий и не хранит их после обработки. Ключ обработчика дает доступ только к API модуля транскрибации.

### Удаление

```bash
docker stop -t 90 mikopbx-stt-worker
docker rm mikopbx-stt-worker
docker volume rm mikopbx-stt-data mikopbx-stt-models     # модели, настройки и UID
docker image rm excla1m/mikopbx-stt-worker:latest
```

Затем в MikoPBX на вкладке **Обработчики** удалите ключ доступа этого обработчика. Если тома не удалять, при повторной установке модель не придется скачивать заново.

### Обновление обработчика

Модели, настройки и UID обработчика хранятся не в самом контейнере, а в томах `mikopbx-stt-models` и `mikopbx-stt-data`. Поэтому для обновления достаточно заменить контейнер на новый из свежего образа: тома остаются на месте, и модели не скачиваются заново.

1. Скачайте новую версию образа:

   ```bash
   docker pull excla1m/mikopbx-stt-worker:latest
   ```

2. Остановите и удалите текущий контейнер. Тома при этом не удаляются:

   ```bash
   docker stop -t 90 mikopbx-stt-worker
   docker rm mikopbx-stt-worker
   ```

3. Запустите контейнер той же командой, что и в шаге 5:

   ```bash
   docker run -d --name mikopbx-stt-worker \
     --restart unless-stopped \
     -v mikopbx-stt-data:/data \
     -v mikopbx-stt-models:/models \
     excla1m/mikopbx-stt-worker:latest
   ```

   Если вы запускали обработчик командой из интерфейса MikoPBX или с дополнительными флагами, повторите ту же команду целиком.

4. Проверьте версию и состояние:

   ```bash
   docker exec mikopbx-stt-worker local-stt-worker status
   ```

   В журнале видно, что модель взята из тома, а не скачана заново: она загружается за пару секунд, а обработчик остается тем же (тот же UID и номер на вкладке **Обработчики**):

   ```
   INFO    local_stt_worker: Local STT Worker Docker 0.1.41, worker docker-stt-e2df5337, PBX https://pbx.example.com
   INFO    local_stt_worker.worker: Registered as docker-stt-e2df5337 (worker #18, platform linux)
   INFO    local_stt_worker.summarization: Summary model Gemma 3 4B ready
   INFO    local_stt_worker.engines: Loading GigaAM v3 (istupakov/gigaam-v3-onnx)
   INFO    local_stt_worker.worker: Model ready in 1.6s
   ```

5. Удалите старый образ, чтобы он не занимал место на диске:

   ```bash
   docker image prune -f
   ```

{% hint style="warning" %}
Не удаляйте тома при обновлении и не добавляйте их в `docker volume prune`: в них хранятся скачанные модели и UID, к которому привязан ключ обработчика.
{% endhint %}

Чтобы закрепить конкретную версию, вместо `latest` укажите тег вида `excla1m/mikopbx-stt-worker:<версия>-cpu`. Список версий есть на вкладке **Tags** в [Docker Hub](https://hub.docker.com/r/excla1m/mikopbx-stt-worker/tags).

<details>

<summary>Если обработчик был установлен через docker compose</summary>

При установке по прежней инструкции модели и настройки хранятся в томах `local-stt-worker_models` и `local-stt-worker_data`. Чтобы перейти на запуск через обычный Docker и сохранить их:

1. В каталоге с `compose.yaml` остановите обработчик без удаления томов:

   ```bash
   cd /opt/mikopbx-stt-worker
   docker compose down
   ```

2. Запустите контейнер со старыми томами:

   ```bash
   docker run -d --name mikopbx-stt-worker \
     --restart unless-stopped \
     -v local-stt-worker_data:/data \
     -v local-stt-worker_models:/models \
     excla1m/mikopbx-stt-worker:latest
   ```

Дальше используйте эти имена томов во всех командах на этой странице. Если настройки задавались в файле `.env`, передайте его флагом `--env-file /opt/mikopbx-stt-worker/.env`.

</details>
