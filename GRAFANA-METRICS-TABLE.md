# Метрики Yandex Managed PostgreSQL для графиков в Grafana

Список метрик, которые можно вынести в панели Grafana (источник — Prometheus, job `yandex-managed-postgresql`). Фильтр по кластеру: `job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8"`; по хосту — `host="<имя_хоста>.mdb.yandexcloud.net"` (мастер или реплика).

| № | Русское название | Имя метрики (Prometheus) | Что показывает |
|---|------------------|--------------------------|----------------|
| 1 | **Загрузка CPU (user)** | `odyssey_cpu_time_user` | Время CPU в режиме user (приложения). Для графика лучше: `rate(odyssey_cpu_time_user{...}[5m])` — загрузка в «ядрах». |
| 2 | **Загрузка CPU (system)** | `odyssey_cpu_time_system` | Время CPU в режиме system (ядро ОС). Для графика: `rate(odyssey_cpu_time_system{...}[5m])`. |
| 3 | **Загрузка CPU (iowait)** | `odyssey_cpu_time_iowait` | Время ожидания I/O. Для графика: `rate(odyssey_cpu_time_iowait{...}[5m])`. |
| 4 | **Суммарная загрузка CPU (user + system)** | — | Выражение: `rate(odyssey_cpu_time_user{...}[5m]) + rate(odyssey_cpu_time_system{...}[5m])` — общая загрузка в ядрах. |
| 5 | **Гарантированные ядра CPU** | `dbaas_conf_cpu_guarantee` | Гарантированное количество ядер по тарифу (конфигурация хоста). |
| 6 | **Количество хостов в подкластере** | `dbaas_conf_hosts_subcluster_*_total` | Число хостов в подкластере (по лейблу `subcluster_name`). Пример: `count by (subcluster_name)(dbaas_conf_hosts_subcluster_ncore_postgresql911_total{cid="..."})`. |
| 7 | **Autovacuum: обычные vacuum** | `postgres_autovacuum_total_regular_vacuums` | Счётчик автоматических vacuum (обычные, не по запросу пользователя). |
| 8 | **Autovacuum: vacuum по запросу пользователя** | `postgres_autovacuum_total_user_vacuums` | Счётчик vacuum, запущенных вручную (VACUUM). |
| 9 | **Autovacuum: макс. число воркеров** | `postgres_autovacuum_autovacuum_max_workers` | Настройка PostgreSQL `autovacuum_max_workers` — сколько процессов autovacuum может работать одновременно. |
| 10 | **Ошибки: отменённые запросы** | `pg_log_counter_error_query_canceled` | Количество отменённых запросов (по логам PostgreSQL). |
| 11 | **Фатальные ошибки подключения** | `pg_log_counter_fatal_connection_failure` | Критичные сбои при установлении подключения (по логам). |

---

## Дополнительные метрики (проверить в Explore)

Если экспортер отдаёт больше метрик из Yandex Monitoring, в Grafana **Explore** можно поискать по префиксам и добавить панели. Ниже — типичные группы; точные имена смотреть в Prometheus/Grafana Explore.

| № | Русское название | Возможное имя / группа | Что показывает |
|---|------------------|-------------------------|----------------|
| 12 | Использование памяти | `memory_*`, `dbaas_*_memory` | Использование RAM хоста или процесса. |
| 13 | Использование диска | `disk_*`, `dbaas_*_disk` | Занятость диска (байты или процент). |
| 14 | Лаг репликации | `replication_lag`, `*_replication_*`, `*_wal_*` | Отставание реплики от мастера (байты или время). Обычно только у реплики. |
| 15 | Активные соединения | `*_connections`, `*_numbackends`, `*_conn_*` | Число активных подключений к БД. |
| 16 | Транзакции: коммиты | `*_xact_commit`, `*_transaction_*commit` | Счётчик закоммиченных транзакций. |
| 17 | Транзакции: откаты | `*_xact_rollback`, `*_transaction_*rollback` | Счётчик откатанных транзакций. |
| 18 | TPS (транзакции в секунду) | — | Выражение: `rate(*_xact_commit{...}[1m]) + rate(*_xact_rollback{...}[1m])`. |
| 19 | Блокировки / ожидания | `*_lock_*`, `*_block*`, `*_wait_*` | Ожидания блокировок, deadlock и т.п. |
| 20 | Буферы кэша (hit ratio) | `*_blks_hit`, `*_blks_read` | Эффективность кэша; hit ratio = hit / (hit + read). |

---

## Как подставлять в запросы

- **Кластер:** везде добавляйте `job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8"` (или переменную `$cluster_id`).
- **Мастер:** `host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"`.
- **Реплика:** `host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"`.
- **Rate для счётчиков:** для метрик-счётчиков (vacuum, ошибки, транзакции) часто нужен `rate(metric{...}[5m])` для отображения «в секунду» или тренда.

Готовые PromQL для мастер/реплика — в [GRAFANA-QUERIES-MASTER-REPLICA.md](GRAFANA-QUERIES-MASTER-REPLICA.md).
