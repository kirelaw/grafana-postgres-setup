# Заливка в GitLab, CI/CD и обновление IAM-токена

---

## Часть 1. Залить изменение в GitLab и запустить CI/CD

В репозиторий попадает **только конфиг Prometheus** (новый job). **IAM-токен в репо не хранится** — он только на сервере в переменных окружения экспортера.

### Шаг 1. Репозиторий на Mac

Если репо ещё не клонирован:

```bash
cd ~/Projects
git clone git@git.nebusfinance.ru:monitoring/prometheus.git
cd prometheus
```

Если уже есть — перейти в каталог и подтянуть изменения:

```bash
cd ~/Projects/prometheus
git pull origin main
```

(Вместо `main` подставьте вашу основную ветку, если она называется иначе, например `master`.)

---

### Шаг 2. Открыть конфиг

Откройте в редакторе файл: **`configs/prometheus.yml`**.

---

### Шаг 3. Добавить job в конец `scrape_configs`

В самый конец списка job'ов (после `haron_prod`), с теми же отступами, что у остальных записей, добавьте:

```yaml
  - job_name: 'yandex-managed-postgresql'
    scrape_interval: 1m
    metrics_path: "/metrics/managed-postgresql"
    static_configs:
      - targets: ['90.156.204.132:9000']
        labels:
          cluster: 'c9qtmqmnbmkqhpgrjoa8'
          source: 'yandex-cloud'
```

Сохраните файл.

---

### Шаг 4. Создать ветку, закоммитить и запушить

Если ветка **main** защищена (пуш в неё запрещён), нужно сделать отдельную ветку и открыть **Merge Request** в GitLab.

В терминале, в каталоге репозитория (коммит у вас уже есть):

```bash
git checkout -b add-yandex-postgresql-exporter
git push origin add-yandex-postgresql-exporter
```

Если коммит ещё не сделан:
```bash
git checkout -b add-yandex-postgresql-exporter
git add configs/prometheus.yml
git commit -m "Add scrape job for Yandex Cloud PostgreSQL exporter (port 9000)"
git push origin add-yandex-postgresql-exporter
```

Если попросит логин/пароль или SSH-ключ — введите данные доступа к GitLab.

---

### Шаг 5. Создать Merge Request и проверить CI/CD

1. Откройте в браузере: **https://git.nebusfinance.ru/monitoring/prometheus**
2. GitLab обычно показывает баннер «You pushed to add-yandex-postgresql-exporter» с кнопкой **Create merge request** — нажмите её. Либо: **Merge requests** → **New merge request** → Source branch: **add-yandex-postgresql-exporter**, Target: **main** → **Create merge request**.
3. Заполните заголовок (например: «Add scrape job for Yandex Cloud PostgreSQL exporter») и нажмите **Create merge request**.
4. После создания MR перейдите в **CI/CD** → **Pipelines** — пайплайн может запуститься по ветке. Дождитесь зелёного статуса (если пайплайн настроен на ветки).
5. Когда MR одобрен (и при необходимости пайплайн прошёл), нажмите **Merge** в интерфейсе MR. После слияния в **main** запустится пайплайн для main (если настроен), и конфиг задеплоится.

Что именно делает пайплайн (деплой конфига на сервер, перезапуск Prometheus и т.д.), зависит от настроек проекта. Если не знаете — уточните у того, кто настраивал CI/CD для monitoring/prometheus.

---

### Шаг 6. Проверка на сервере

После успешного пайплайна:

- Откройте **боевой** Prometheus (тот, что на 9090, не тестовый на 9091): **http://90.156.204.132:9090**
- **Status** → **Targets** — должен быть target **yandex-managed-postgresql** в состоянии **UP**.

Если target'а нет или он Down — на сервере посмотрите, обновился ли файл конфига и перезапустился ли (или перезагрузил конфиг) контейнер/сервис Prometheus. При необходимости перезапуск или reload делают те, кто поддерживает этот пайплайн.

---

## Часть 2. Просроченный IAM-токен — что делать

**Токен нигде в GitLab не лежит.** Он используется только на сервере 90.156.204.132 в контейнере **yandex-exporter** (переменные `YC_TOKEN` и `YC_FOLDER_ID`). В конфигах репозитория его подставлять не нужно.

### Когда токен просрочится (примерно через 12 часов)

1. **На Mac** (где настроен `yc`):
   ```bash
   yc iam create-token
   ```
   Скопировать вывод (строка `t1.9eu...`).

2. **На сервере** — перезапустить экспортер с новым токеном:
   ```bash
   ssh app_user@90.156.204.132
   cd ~/yandex-exporter
   export YC_FOLDER_ID="b1gk2vjurfataidm7o29"
   export YC_TOKEN="сюда_вставить_новый_токен"
   docker compose up -d --force-recreate
   exit
   ```

Готово. Конфиги в GitLab трогать не нужно — только переменные окружения на сервере при перезапуске контейнера.

### Как реже обновлять токен вручную (по желанию)

- **Обновлять токен по расписанию:** на сервере можно повесить cron (например, раз в 6–10 часов), который вызывает скрипт: получить новый токен (если у вас на сервере есть `yc` и авторизация) и перезапустить контейнер с новым `YC_TOKEN`. Либо использовать **авторизованный ключ** сервисного аккаунта и скрипт, который по ключу получает IAM-токен и перезапускает экспортер — тогда один раз настраиваете ключ и cron, дальше токен обновляется автоматически. Детали — в документации Yandex Cloud (IAM token for service account, authorized key).
- Пока можно ограничиться ручным обновлением раз в ~12 часов, если экспортер не критичен 24/7.

---

## Краткий чеклист

| Действие | Где |
|----------|-----|
| Добавить job в `configs/prometheus.yml` | Репозиторий на Mac |
| `git add`, `commit`, `push` | Терминал на Mac |
| Проверить пайплайн | GitLab → CI/CD → Pipelines |
| Проверить target UP | http://90.156.204.132:9090 → Status → Targets |
| Обновить просроченный токен | На Mac: `yc iam create-token`; на сервере: задать `YC_TOKEN` и `docker compose up -d --force-recreate` в `~/yandex-exporter` |

Токен в конфиги GitLab не вставлять и не коммитить.
