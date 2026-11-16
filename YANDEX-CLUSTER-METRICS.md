# Графики состояния кластера PostgreSQL (CPU и др.) как в Yandex Cloud

Графики из интерфейса Yandex Cloud (Maximum CPU usage и т.п.) строятся по **метрикам инфраструктуры** из Yandex Monitoring. Чтобы такие же были в Grafana, метрики нужно подтянуть в ваш Prometheus и строить дашборд по нему.

Схема:

```
Yandex Monitoring API → экспортер (переводит в Prometheus) → Prometheus → Grafana
```

---

## Что понадобится

1. **Service Account в Yandex Cloud** с ролью доступа к метрикам (например `monitoring.viewer` или права на папку с кластером).
2. **IAM-токен** этого сервисного аккаунта (или авторизованного пользователя).
3. **Folder ID** — идентификатор каталога, в котором находится кластер PostgreSQL.
4. **ID кластера** — у вас уже есть: `c9qtmqmnbmkqhpgrjoa8` (из хоста `c-c9qtmqmnbmkqhpgrjoa8.ro.mdb.yandexcloud.net`).

---

## Шаг 1. Узнать Folder ID

В консоли Yandex Cloud: выберите каталог с кластером → в блоке «Общая информация» скопируйте **Идентификатор каталога** (например `b1gxxxxxxxxxx`).

---

## Шаг 2. Получить IAM-токен

**Вариант A — от имени пользователя (для теста):**

```bash
yc iam create-token
```

**Вариант B — от сервисного аккаунта (для продакшена):**

Создайте сервисный аккаунт, выдайте ему роль `monitoring.viewer` на каталог, затем:

```bash
yc iam create-token --service-account-name <имя_сервисного_аккаунта>
```

Токен живёт недолго (часы), для постоянной работы лучше использовать **авторизованный ключ** и получать токен по нему (см. [документацию Yandex](https://cloud.yandex.com/en/docs/iam/operations/iam-token/create-for-sa)).

---

## Шаг 3. Запустить экспортер метрик Yandex Cloud на сервере

Экспортер запрашивает [Prometheus-метрики](https://cloud.yandex.com/en/docs/monitoring/api-ref/MetricsData/prometheusMetrics) из Yandex Monitoring API и отдаёт их по HTTP в формате Prometheus. Ваш Prometheus будет скрейпить этот endpoint.

**На сервере (90.156.204.132), где уже крутятся Docker и Prometheus:**

```bash
# каталог в домашней директории (без прав в /opt)
mkdir -p ~/yandex-exporter
cd ~/yandex-exporter
```

Создайте файл `docker-compose.yml`:

```yaml
version: '3.8'
services:
  yandex-exporter:
    image: kennyopennix/prometheus-exporter-yandex-cloud:latest
    container_name: yandex-exporter
    restart: unless-stopped
    ports:
      - "9000:9000"
    environment:
      YC_FOLDER_ID: "${YC_FOLDER_ID}"
      YC_TOKEN: "${YC_TOKEN}"
    # только PostgreSQL — при необходимости добавьте другие сервисы
    # YC_SERVICES: "managed-postgresql"
```

Запуск с подстановкой переменных (токен и folder id подставьте свои):

```bash
export YC_FOLDER_ID="b1gxxxxxxxxxx"
export YC_TOKEN="t1.9eu..."
docker compose up -d
```

Проверка:

```bash
curl -s "http://localhost:9000/metrics/managed-postgresql" | head -80
```

Если видите метрики в формате Prometheus (`# TYPE ...`, `metric_name{label="value"} ...`) — экспортер работает.

---

## Шаг 4. Добавить job в Prometheus

В репозитории конфигурации Prometheus (`git@git.nebusfinance.ru:monitoring/prometheus.git`) в `prometheus.yml` (или в подключаемый файл с `scrape_configs`) добавьте:

```yaml
scrape_configs:
  # ... существующие job'ы ...

  - job_name: 'yandex-managed-postgresql'
    scrape_interval: 1m
    metrics_path: "/metrics/managed-postgresql"
    static_configs:
      - targets: ['host.docker.internal:9000']
        labels:
          cluster: 'c9qtmqmnbmkqhpgrjoa8'
```

Если Prometheus и экспортер на **одном и том же хосте**, укажите вместо `host.docker.internal` адрес контейнера или `localhost`, например:

```yaml
      - targets: ['90.156.204.132:9000']
```

или, если экспортер в той же Docker-сети что и Prometheus, имя сервиса:

```yaml
      - targets: ['yandex-exporter:9000']
```

После деплоя конфига (через ваш CI/CD) в Prometheus → Status → Targets должен появиться target `yandex-managed-postgresql` в состоянии UP.

---

## Шаг 5. Дашборд в Grafana

1. В Grafana уже должен быть источник данных **Prometheus** (тот, что смотрит на ваш сервер).
2. Импортируйте дашборд:
   - **Dashboards** → **Import** → **Upload JSON file** и выберите файл  
     `dashboards/yandex-postgresql-cluster.json`  
     из этого репозитория (или скопируйте его содержимое и вставьте в **Import via panel json**).
   - Укажите источник данных **Prometheus** (ваш существующий).
3. Если верхняя панель «Maximum CPU usage» пустая — откройте **Explore** (источник Prometheus), выполните запрос по лейблам (например `{service="managed-postgresql", resource_type="cluster"}`) и посмотрите, какие имена метрик приходят. Подправьте запрос в панели (вместо `cpu` может быть другое имя, например с префиксом).

Если дашборда ещё нет — создайте новый дашборд и добавьте панели вручную.

### Как узнать имена метрик

В Grafana: **Explore** → выберите источник **Prometheus** → в поле запроса начните вводить имя метрики или лейблы. Примеры:

- метрики с «cpu» в имени: `{__name__=~".*cpu.*"}`
- метрики managed-postgresql по каталогу/кластеру:  
  `{resource_type="cluster", resource_id="c9qtmqmnbmkqhpgrjoa8"}`  
  или по сервису:  
  `{service="managed-postgresql"}`

По выпадающим подсказкам выберите нужные метрики (например, загрузка CPU по нодам/тегам) и постройте по ним графики так же, как в интерфейсе Yandex Cloud (максимум по сериям, разбивка по systag и т.д.).

---

## Обновление IAM-токена

Токен имеет ограниченный срок жизни. Варианты:

1. **Cron** на сервере: периодически вызывать `yc iam create-token` и перезапускать контейнер экспортера с новым `YC_TOKEN`.
2. **Сервисный аккаунт + авторизованный ключ**: скрипт по расписанию получает новый токен, подставляет его в `docker-compose` или в systemd-unit и перезапускает экспортер.

После смены токена перезапуск:

```bash
cd ~/yandex-exporter
export YC_TOKEN="новый_токен"
export YC_FOLDER_ID="b1g..."
docker compose up -d --force-recreate
```

---

## Краткий чеклист

| Шаг | Действие |
|-----|----------|
| 1 | Узнать Folder ID в консоли Yandex Cloud |
| 2 | Создать IAM-токен (`yc iam create-token` или от сервисного аккаунта) |
| 3 | Запустить контейнер экспортера с `YC_FOLDER_ID` и `YC_TOKEN` |
| 4 | Проверить `curl http://localhost:9000/metrics/managed-postgresql` |
| 5 | Добавить job `yandex-managed-postgresql` в Prometheus и задеплоить |
| 6 | В Grafana импортировать/создать дашборд и привязать к Prometheus |

После этого графики состояния кластера (CPU и другие метрики из Yandex Monitoring) будут отображаться в Grafana так же, как в интерфейсе Yandex Cloud.
