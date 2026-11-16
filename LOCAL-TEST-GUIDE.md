# Локальный тест: новый job Prometheus и обновление IAM-токена

Два блока: (1) обновить просроченный IAM-токен и экспортер на сервере, (2) локально проверить, что конфиг Prometheus с новым job'ом валиден и что target до экспортера доступен.

---

## Часть 1. Обновить IAM-токен и экспортер на сервере

Токен живёт примерно 12 часов. Когда истекает, экспортер перестаёт отдавать метрики. Нужно выдать новый токен и перезапустить контейнер.

### На вашем Mac (в терминале)

1. Получить новый IAM-токен:
   ```bash
   yc iam create-token
   ```
   Скопировать вывод (строка вида `t1.9eu...`).

2. Подключиться к серверу и перезапустить экспортер с новым токеном:
   ```bash
   ssh app_user@90.156.204.132
   ```
   На сервере:
   ```bash
   cd ~/yandex-exporter
   export YC_FOLDER_ID="b1gk2vjurfataidm7o29"
   export YC_TOKEN="ВСТАВЬТЕ_СЮДА_НОВЫЙ_ТОКЕН"
   docker compose up -d --force-recreate
   exit
   ```

3. Проверить, что метрики снова отдаются:
   ```bash
   curl -s "http://90.156.204.132:9000/metrics/managed-postgresql" | head -20
   ```
   Должны быть строки в формате Prometheus. Если порт 9000 снаружи закрыт файрволом, эту проверку делайте с самого сервера: `curl -s "http://localhost:9000/metrics/managed-postgresql" | head -20`.

После этого экспортер снова будет отдавать метрики, и локальный Prometheus сможет их скрейпить (если с вашего Mac доступен 90.156.204.132:9000).

---

## Часть 2. Локальный тест конфига Prometheus (на Mac)

Цель: убедиться, что `prometheus.yml` с новым job'ом в конце `scrape_configs` — корректный и что Prometheus поднимается и видит target.

### Шаг 1. Перейти в каталог с тестовым конфигом

В терминале на Mac:

```bash
cd /Users/kirelaw/Projects/grafana-postgres-setup/prometheus-local-test
```

Там уже лежит файл `prometheus.yml` с вашими job'ами и добавленным в конец `yandex-managed-postgresql` (target `90.156.204.132:9000`).

### Шаг 2. Запустить Prometheus в Docker с этим конфигом

Один запуск (фоновый контейнер):

```bash
docker run -d --name prometheus-local-test \
  -p 9090:9090 \
  -v "$(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml:ro" \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/prometheus \
  --web.enable-lifecycle
```

Если порт 9090 занят, замените на другой, например `-p 9091:9090`.

### Шаг 3. Проверить, что Prometheus стартовал

- Откройте в браузере: **http://localhost:9090**
- **Status** → **Configuration** — должна отображаться ваша конфигурация, в конце — job `yandex-managed-postgresql`.
- **Status** → **Targets** — в списке должен быть target **yandex-managed-postgresql** с адресом `90.156.204.132:9000`.

Интерпретация:
- **UP** — с вашего Mac до экспортера есть доступ, скрейп работает. Тест пройден.
- **DOWN** (connection refused / timeout) — с Mac до `90.156.204.132:9000` доступа нет (файрвол или экспортер не слушает снаружи). При этом сам конфиг валиден; на сервере, где Prometheus и экспортер рядом, target будет UP.

### Шаг 4. Остановить и удалить тестовый контейнер

Когда проверка закончена:

```bash
docker stop prometheus-local-test
docker rm prometheus-local-test
```

---

## Если хотите тестировать только новый job (без внешних целей)

Можно временно подменить конфиг на минимальный: только `yandex-managed-postgresql`. В каталоге `prometheus-local-test` создайте, например, `prometheus-minimal.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'yandex-managed-postgresql'
    scrape_interval: 1m
    metrics_path: "/metrics/managed-postgresql"
    static_configs:
      - targets: ['90.156.204.132:9000']
        labels:
          cluster: 'c9qtmqmnbmkqhpgrjoa8'
          source: 'yandex-cloud'
```

И запустите Prometheus с ним:

```bash
docker run -d --name prometheus-local-test \
  -p 9090:9090 \
  -v "$(pwd)/prometheus-minimal.yml:/etc/prometheus/prometheus.yml:ro" \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/prometheus \
  --web.enable-lifecycle
```

Дальше — те же проверки: Configuration и Targets в http://localhost:9090.

---

## Краткий чеклист

| # | Действие |
|---|----------|
| 1 | На Mac: `yc iam create-token` → скопировать токен |
| 2 | На сервере: в `~/yandex-exporter` задать `YC_TOKEN` и `YC_FOLDER_ID`, выполнить `docker compose up -d --force-recreate` |
| 3 | Проверить метрики: `curl http://90.156.204.132:9000/metrics/managed-postgresql` (или с сервера localhost:9000) |
| 4 | На Mac: `cd /Users/kirelaw/Projects/grafana-postgres-setup/prometheus-local-test` |
| 5 | Запустить: `docker run -d --name prometheus-local-test -p 9090:9090 -v "$(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml:ro" prom/prometheus:latest --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/prometheus --web.enable-lifecycle` |
| 6 | В браузере: http://localhost:9090 → Status → Configuration и Status → Targets |
| 7 | Остановить: `docker stop prometheus-local-test && docker rm prometheus-local-test` |

После успешного локального теста можно переносить изменение в репозиторий и запускать CI/CD.

---

## Вариант: тест на сервере (если на Mac нет Docker)

Если Docker на Mac не установлен, можно проверить конфиг и доступ к экспортеру **на том же сервере**, где уже крутится экспортер. Тогда target — `localhost:9000`.

### 1. Скопировать тестовый конфиг на сервер

На **Mac** (из каталога `prometheus-local-test`):

```bash
scp /Users/kirelaw/Projects/grafana-postgres-setup/prometheus-local-test/prometheus-test-on-server.yml app_user@90.156.204.132:~/yandex-exporter/
```

### 2. На сервере запустить Prometheus с этим конфигом

**Важно:** Prometheus запущен **в контейнере**. Для него `localhost` — это сам контейнер, а не хост, поэтому `localhost:9000` даёт *connection refused*. Нужно скрейпить **хост**. Есть два варианта.

**Вариант A — через gateway хоста (рекомендуется)**

На Linux в default bridge-сети хост доступен по адресу **172.17.0.1**. Скопируйте конфиг с target `172.17.0.1:9000`:

На Mac:
```bash
scp /Users/kirelaw/Projects/grafana-postgres-setup/prometheus-local-test/prometheus-test-on-server-bridge.yml app_user@90.156.204.132:~/yandex-exporter/
```

На сервере (сначала остановите старый тестовый контейнер, если он ещё крутится):
```bash
docker stop prometheus-test 2>/dev/null; docker rm prometheus-test 2>/dev/null
cd ~/yandex-exporter
docker run -d --name prometheus-test \
  -p 9091:9090 \
  -v "$(pwd)/prometheus-test-on-server-bridge.yml:/etc/prometheus/prometheus.yml:ro" \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/prometheus \
  --web.enable-lifecycle
```

**Вариант B — с сетью хоста**

Если 172.17.0.1 не сработает, запустите контейнер с `--network host`. Тогда Prometheus будет использовать сеть хоста и `localhost:9000` станет хостом. Учтите: контейнер будет слушать порт 9090 на хосте (как и боевой Prometheus), поэтому на время теста боевой лучше остановить или тест делать на другой машине.

### 3. Проверить в браузере

Откройте: **http://90.156.204.132:9091**

- **Status** → **Configuration** — должен быть job `yandex-managed-postgresql` с `targets: ['localhost:9000']`.
- **Status** → **Targets** — target **yandex-managed-postgresql** должен быть в состоянии **UP** (экспортер на том же хосте).

### 4. Удалить тестовый контейнер

На сервере:

```bash
docker stop prometheus-test
docker rm prometheus-test
```

После этого можно спокойно пушить изменение в GitLab и запускать CI/CD (в репо target будет `90.156.204.132:9000` для боевого Prometheus).
