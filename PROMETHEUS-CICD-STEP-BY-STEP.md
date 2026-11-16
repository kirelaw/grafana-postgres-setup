# Шаг 3: Добавить job в Prometheus через Git и CI/CD

Экспортер отдаёт метрики по **HTTP на порту 9000** (`http://localhost:9000/metrics/managed-postgresql`). В вашем `prometheus.yml` остальные job'ы ходят по HTTPS на 443 — это другие цели. Для Yandex-экспортера добавляется **отдельный job** с целевым хостом и портом 9000, без `scheme: https`.

Ниже — как правильно внести изменение через репозиторий и пуш.

---

## Пошагово: от клона до пуша

### 1. Склонировать репозиторий к себе на Mac (если ещё нет)

В терминале:

```bash
cd ~/Projects
git clone git@git.nebusfinance.ru:monitoring/prometheus.git
cd prometheus
```

Если репозиторий уже есть в другом каталоге — откройте его и сделайте `git pull`, чтобы подтянуть последние изменения:

```bash
cd /путь/к/prometheus
git pull origin main
```

---

### 2. Открыть конфиг

Файл конфига у вас: **`configs/prometheus.yml`** (как на скрине: `prometheus / configs / prometheus.yml`).

---

### 3. Добавить новый job в `scrape_configs`

В блок **`scrape_configs`** нужно добавить ещё один job — в конец списка (после `haron_prod`), с **отступом как у остальных** (два пробела).

Добавьте такой фрагмент:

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

Важно:
- **Порты другие** у других job'ов (443, HTTPS) — это нормально: у них другие цели. Для экспортера используется **порт 9000** и HTTP по умолчанию (scheme не указываем).
- **targets** — адрес сервера, где крутится экспортер (90.156.204.132) и порт 9000. Если Prometheus и экспортер на одной машине, можно указать `localhost:9000` или оставить IP.

Пример, как должен выглядеть конец файла:

```yaml
scrape_configs:
  - job_name: 'haron_stage'
    ...
  - job_name: 'anketa_prod'
    ...
  - job_name: 'site_prod'
    ...
  - job_name: 'haron_prod'
    ...
  - job_name: 'yandex-managed-postgresql'
    scrape_interval: 1m
    metrics_path: "/metrics/managed-postgresql"
    static_configs:
      - targets: ['90.156.204.132:9000']
        labels:
          cluster: 'c9qtmqmnbmkqhpgrjoa8'
          source: 'yandex-cloud'
```

Проверьте отступы (2 пробела для полей внутри job, 4 пробела для `static_configs` и т.д.), иначе Prometheus не примет конфиг.

---

### 4. Сохранить, закоммитить и запушить

В каталоге репозитория на Mac:

```bash
git status
git add configs/prometheus.yml
git commit -m "Add scrape job for Yandex Cloud PostgreSQL exporter (metrics on :9000)"
git push origin main
```

Если основная ветка у вас не `main`, подставьте её имя (например `master`).

---

### 5. Что делает CI/CD после пуша

Это зависит от настроек пайплайна в GitLab (monitoring/prometheus). Обычно бывает одно из двух:

- **Вариант A:** CI копирует обновлённый `configs/prometheus.yml` на сервер (90.156.204.132) в каталог, откуда Prometheus читает конфиг, и перезапускает/перезагружает Prometheus.
- **Вариант B:** Только копирование файла; перезагрузку конфига нужно сделать вручную (например, `curl -X POST http://localhost:9090/-/reload` при включённом `--web.enable-lifecycle-api`).

Рекомендуется:
- Открыть в GitLab репозиторий **monitoring/prometheus** → **CI/CD** → **Pipelines** и убедиться, что после пуша пайплайн прошёл успешно.
- На сервере проверить, что конфиг обновился и Prometheus перечитал его (логи контейнера/сервиса или **Prometheus** → **Status** → **Configuration** / **Targets** и появление target'а `yandex-managed-postgresql` в состоянии UP).

Если в пайплайне есть шаг вроде «deploy config» или «reload prometheus», после успешного пайплайна новый job уже должен работать.

---

### 6. Проверка на сервере (по желанию)

Если есть доступ по SSH к 90.156.204.132:

- Убедиться, что на сервере лежит обновлённый `prometheus.yml` с job'ом `yandex-managed-postgresql`.
- Если Prometheus не перезагружает конфиг сам — перезапустить контейнер/сервис или отправить reload (если включён API).
- В веб-интерфейсе Prometheus: **Status** → **Targets** — target `yandex-managed-postgresql` должен быть в состоянии **UP**.

---

## Краткий чеклист

| Шаг | Действие |
|-----|----------|
| 1 | На Mac: `git clone` или `git pull` репозитория `monitoring/prometheus` |
| 2 | Открыть `configs/prometheus.yml` |
| 3 | В конец `scrape_configs` добавить job `yandex-managed-postgresql` с `targets: ['90.156.204.132:9000']` и `metrics_path: "/metrics/managed-postgresql"` |
| 4 | `git add`, `git commit`, `git push origin main` |
| 5 | Проверить прохождение пайплайна в GitLab и при необходимости перезагрузку Prometheus на сервере |
| 6 | В Prometheus → Targets убедиться, что `yandex-managed-postgresql` в UP |

После этого можно переходить к шагу 4 — импорту дашборда в Grafana.
