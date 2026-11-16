# Запросы для графиков: мастер и реплика

Общий префикс фильтров: `job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8"`.

- **Мастер:** `host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"`
- **Реплика:** `host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"`

Ниже — готовые PromQL для копирования в панели (режим **Code**). Unit и название панели указаны в скобках.

---

## Мастер (rc1b)

### 1. CPU (user + system) — загрузка в «ядрах»
**Панель:** CPU time (Master)  
**Unit:** short (или none)

```promql
rate(odyssey_cpu_time_user{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}[5m])
+ rate(odyssey_cpu_time_system{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}[5m])
```

### 2. CPU по типам (user / system / iowait) — Master
**Панель:** CPU by type (Master)  
**Unit:** short  
Три запроса в одной панели (A, B, C):

- A (user):  
`rate(odyssey_cpu_time_user{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}[5m])`  
Легенда: `user`
- B (system):  
`rate(odyssey_cpu_time_system{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}[5m])`  
Легенда: `system`
- C (iowait):  
`rate(odyssey_cpu_time_iowait{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}[5m])`  
Легенда: `iowait`

### 3. Гарантированные ядра CPU — Master
**Панель:** CPU guarantee (Master)  
**Unit:** short

```promql
dbaas_conf_cpu_guarantee{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}
```

### 4. Autovacuum: обычные vacuum — Master
**Панель:** Autovacuum regular (Master)  
**Unit:** short

```promql
postgres_autovacuum_total_regular_vacuums{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}
```

### 5. Autovacuum: user-initiated vacuum — Master
**Панель:** Autovacuum user (Master)  
**Unit:** short

```promql
postgres_autovacuum_total_user_vacuums{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}
```

### 6. Ошибки: отменённые запросы — Master
**Панель:** Errors query canceled (Master)  
**Unit:** short

```promql
pg_log_counter_error_query_canceled{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}
```

### 7. Критично: фатальные ошибки подключения — Master
**Панель:** Fatal connection failures (Master)  
**Unit:** short

```promql
pg_log_counter_fatal_connection_failure{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}
```

### 8. Autovacuum max workers — Master (настройка)
**Панель:** Autovacuum max workers (Master)  
**Unit:** short

```promql
postgres_autovacuum_autovacuum_max_workers{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}
```

---

## Реплика (rc1d)

### 1. CPU (user + system) — загрузка в «ядрах»
**Панель:** CPU time (Replica)  
**Unit:** short

```promql
rate(odyssey_cpu_time_user{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}[5m])
+ rate(odyssey_cpu_time_system{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}[5m])
```

### 2. CPU по типам (user / system / iowait) — Replica
**Панель:** CPU by type (Replica)  
**Unit:** short  
Три запроса в одной панели:

- A: `rate(odyssey_cpu_time_user{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}[5m])` — `user`
- B: `rate(odyssey_cpu_time_system{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}[5m])` — `system`
- C: `rate(odyssey_cpu_time_iowait{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}[5m])` — `iowait`

### 3. Гарантированные ядра CPU — Replica
**Панель:** CPU guarantee (Replica)  
**Unit:** short

```promql
dbaas_conf_cpu_guarantee{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}
```

### 4. Autovacuum: обычные vacuum — Replica
**Панель:** Autovacuum regular (Replica)  
**Unit:** short

```promql
postgres_autovacuum_total_regular_vacuums{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}
```

### 5. Autovacuum: user vacuum — Replica
**Панель:** Autovacuum user (Replica)  
**Unit:** short

```promql
postgres_autovacuum_total_user_vacuums{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}
```

### 6. Ошибки: отменённые запросы — Replica
**Панель:** Errors query canceled (Replica)  
**Unit:** short

```promql
pg_log_counter_error_query_canceled{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}
```

### 7. Критично: фатальные ошибки подключения — Replica
**Панель:** Fatal connection failures (Replica)  
**Unit:** short

```promql
pg_log_counter_fatal_connection_failure{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}
```

### 8. Autovacuum max workers — Replica
**Панель:** Autovacuum max workers (Replica)  
**Unit:** short

```promql
postgres_autovacuum_autovacuum_max_workers{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}
```

---

## Дополнительно (если метрики есть в экспорте)

Проверьте в Explore наличие метрик — если есть, добавьте панели с тем же фильтром по `host`.

- **Replication lag (только реплика):** в Explore выполните  
  `{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}`
  и поищите метрики с `replication`, `lag`, `wal`, `bytes` в имени.
- **Соединения:** поиск по `connection`, `conn`, `session`, `active`.
- **Транзакции / TPS:** поиск по `xact_commit`, `xact_rollback`, `transaction`, `tps`.
- **Блокировки:** по `lock`, `block`, `wait`.

Если какая-то метрика из списка не существует в вашем экспортере, панель будет пустой — её можно удалить или заменить запросом на реальное имя метрики из Explore.
