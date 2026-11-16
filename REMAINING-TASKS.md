# Оставшиеся задачи: графики и алерты в Grafana

Список того, что осталось сделать, чтобы стабильно смотреть графики и при необходимости получать алерты.

---

## 1. MR и CI/CD

- [ ] **Дождаться апрува Merge Request** (add-yandex-postgresql-exporter → main) и нажать **Merge** в GitLab.
- [ ] **После слияния:** проверить в GitLab **CI/CD** → **Pipelines** — пайплайн для main прошёл успешно.
- [ ] Открыть боевой Prometheus: **http://90.156.204.132:9090** → **Status** → **Targets** — target **yandex-managed-postgresql** в состоянии **UP**.

---

## 2. Дашборд в Grafana

- [ ] Открыть Grafana: **http://90.156.204.132:8003** (или ваш URL/порт).
- [ ] **Dashboards** → **Import** → **Upload JSON file**.
- [ ] Выбрать файл: **`grafana-postgres-setup/dashboards/yandex-postgresql-cluster.json`** (из этого репозитория на Mac можно скопировать содержимое и вставить в **Import via panel json**).
- [ ] Указать источник данных **Prometheus** (ваш существующий).
- [ ] Сохранить. Проверить, что панели (CPU, метрики кластера) показывают данные.

---

## 3. Автоматическое обновление IAM-токена

Чтобы не обновлять токен вручную каждые 12 часов:

- [ ] Прочитать **`IAM-TOKEN-AUTOMATION.md`** в этом проекте.
- [ ] В консоли Yandex Cloud создать **авторизованный ключ** для сервисного аккаунта **postgre-grafana** и скачать JSON.
- [ ] Положить ключ на сервер в `~/yandex-exporter/yc-sa-key.json`, права `600`.
- [ ] Установить на сервере **yc** (Yandex CLI) и проверить получение токена по ключу.
- [ ] Создать скрипт **`~/yandex-exporter/refresh-token.sh`** (получение токена + `docker compose up -d --force-recreate`).
- [ ] Добавить в **cron** запуск скрипта каждые 6 часов: `crontab -e` → строка `0 */6 * * * /home/app_user/yandex-exporter/refresh-token.sh >> /home/app_user/yandex-exporter/refresh-token.log 2>&1`.

Подробные шаги — в **IAM-TOKEN-AUTOMATION.md**.

**Тестовый контейнер Prometheus:** если на сервере ещё остался контейнер `prometheus-test` (локальная проверка конфига), его можно удалить: `docker stop prometheus-test && docker rm prometheus-test`. Боевой экспортер — контейнер **yandex-exporter**, его не трогать.

---

## 4. Алерты в Grafana (по желанию)

Когда дашборд работает и метрики есть:

- [ ] В Grafana: **Alerting** → **Alert rules** → **New alert rule**.
- [ ] Выбрать источник **Prometheus**, написать запрос по метрикам PostgreSQL (например, высокий CPU, недоступность кластера).
- [ ] Настроить **Contact points** (канал уведомлений: email, Telegram, Slack и т.д.).
- [ ] Сохранить правило. При срабатывании условия будут приходить уведомления.

Конкретные условия (пороги, метрики) можно подобрать после просмотра данных на дашборде.

---

## Краткий порядок

| # | Задача |
|---|--------|
| 1 | Апрув и merge MR → проверка CI/CD и target в Prometheus |
| 2 | Импорт дашборда в Grafana и проверка графиков |
| 3 | Настройка автоматического обновления IAM-токена (ключ + скрипт + cron) |
| 4 | При необходимости — алерты в Grafana по метрикам PostgreSQL |

Постоянного («перманентного») IAM-токена в Yandex Cloud нет — только автоматизация через ключ и cron, как в **IAM-TOKEN-AUTOMATION.md**.
