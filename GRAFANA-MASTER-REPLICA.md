# Графики отдельно по мастеру и по реплике

По консоли Yandex Cloud (раздел «Хосты» кластера ncore-postgresql911) роли такие:

| Host (FQDN в метриках) | Роль в консоли |
|------------------------|----------------|
| `rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net` | **MASTER**  |
| `rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net` | **REPLICA** |

В PromQL различаем по лейблу **host** с точным значением (или по началу имени: `host=~"rc1b-.*"` = мастер, `host=~"rc1d-.*"` = реплика).

---

## 1. Фильтры по роли

| Роль   | Фильтр в PromQL |
|--------|------------------|
| Мастер | `host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"` или `host=~"rc1b-.*"` |
| Реплика| `host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"` или `host=~"rc1d-.*"` |

---

## 2. Готовые запросы для панелей

Подставьте свой `cid` (кластер), если отличается. Источник данных — ваш Prometheus (например Prometheus-2).

### CPU time — только мастер (rc1b)

```promql
rate(odyssey_cpu_time_user{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}[5m])
+ rate(odyssey_cpu_time_system{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}[5m])
```

Легенда: `Master ({{host}})` или просто `Master`.

### CPU time — только реплика (rc1d)

```promql
rate(odyssey_cpu_time_user{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}[5m])
+ rate(odyssey_cpu_time_system{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}[5m])
```

Легенда: `Replica ({{host}})` или просто `Replica`.

### Гарантированные ядра — мастер / реплика

- Мастер:  
  `dbaas_conf_cpu_guarantee{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}`
- Реплика:  
  `dbaas_conf_cpu_guarantee{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}`

---

## 3. Как добавить в дашборд

1. **Add panel** в существующем дашборде.
2. Data source — ваш Prometheus.
3. Режим **Code** (не Builder).
4. Вставьте нужный запрос выше (мастер или реплика).
5. **Title** панели: например «CPU (master)» и «CPU (replica)».
6. Сохраните панель и дашборд.

Для других метрик (postgres_*, odyssey_* и т.д.) добавляйте к запросу тот же фильтр по host:
- Мастер: `host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"`
- Реплика: `host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"`
