# Пять графиков: мастер и реплика

Фильтры по кластеру: `job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8"`.  
Мастер: `host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"`.  
Реплика: `host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"`.

В Grafana можно вынести `cid` в переменную `$cluster_id` и подставлять в запросы.

---

## 1. Загрузка ЦП общая всего кластера

**Название графика:** Загрузка ЦП общая всего кластера  

**Запрос (одна панель, сумма по всем хостам кластера):**

```promql
sum(rate(odyssey_cpu_time_user{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8"}[5m]))
+ sum(rate(odyssey_cpu_time_system{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8"}[5m]))
```

- **Unit:** short (ядра) или percent (если нужно от гарантированных ядер).
- Опционально второй ряд — лимит:  
  `sum(dbaas_conf_cpu_guarantee{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8"})`  
  легенда: «Гарантия (ядра)».

---

## 2. Загрузка ОЗУ

**Название графика:** Загрузка ОЗУ  

Два ряда (мастер и реплика) в одной панели — по одному запросу на хост. Если в экспорте есть метрика использования памяти по хосту (например с именем вроде `memory_usage_bytes` или `dbaas_memory_*`), подставьте её вместо `MEMORY_METRIC` и при необходимости смените unit на `bytes` или `percentunit`.

**Вариант A (если есть метрика по хосту с лейблом `host`):**

- Запрос A (мастер), легенда `Мастер`:
```promql
MEMORY_METRIC{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}
```

- Запрос B (реплика), легенда `Реплика`:
```promql
MEMORY_METRIC{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}
```

**Вариант B (универсальный — по хостам из любой метрики с лейблом `host`):**

Найдите в **Explore** метрику, в имени которой есть `memory` или `ram` (например `dbaas_memory_usage_bytes`, `node_memory_*`). Затем используйте её в запросах выше вместо `MEMORY_METRIC`. Если метрика одна на весь кластер без `host`, оставьте один запрос без фильтра по `host`.

**Запасной вариант (пока нет метрики памяти):** можно временно использовать пустой запрос или заглушку и добавить панель после появления метрики в экспорте.

---

## 3. Использованное место на диске

**Название графика:** Использованное место на диске  

Два ряда: мастер и реплика. Имя метрики нужно уточнить в **Explore** (поиск по `disk`, `filesystem`, `usage`, `bytes`).

**Вариант A (метрика по хосту):**

- Запрос A (мастер), легенда `Мастер`:
```promql
DISK_USED_METRIC{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}
```

- Запрос B (реплика), легенда `Реплика`:
```promql
DISK_USED_METRIC{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}
```

**Подстановка:** замените `DISK_USED_METRIC` на реальное имя из Prometheus (например `dbaas_disk_usage_bytes`, `node_filesystem_size_bytes - node_filesystem_avail_bytes` или аналог). **Unit:** bytes → в Grafana выберите unit «bytes (IEC)» или «bytes (SI)».

---

## 4. Доступна ли база данных

**Название графика:** Доступность базы данных  

Доступность считаем по тому, что Prometheus успешно скрейпит экспортер (target в состоянии UP). Один график на весь кластер.

**Запрос:**

```promql
up{job="yandex-managed-postgresql"}
```

- Значение **1** — экспортер отвечает, метрики кластера поступают (база считается доступной).
- Значение **0** — скрейп не удался (нет доступа к БД/экспортеру).

**Unit:** short. Можно оформить панель как **Stat** или **Gauge**: 1 = доступна, 0 = недоступна.

---

## 5. Количество подключений к базе данных

**Название графика:** Количество подключений к базе данных  

Два ряда: мастер и реплика. Имя метрики уточните в **Explore** (поиск по `connection`, `numbackends`, `conn`, `sessions`).

**Вариант A (метрика по хосту):**

- Запрос A (мастер), легенда `Мастер`:
```promql
CONNECTIONS_METRIC{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1b-819u4h64f3fpb1js.mdb.yandexcloud.net"}
```

- Запрос B (реплика), легенда `Реплика`:
```promql
CONNECTIONS_METRIC{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8", host="rc1d-iq3h6hgh3cc339ih.mdb.yandexcloud.net"}
```

**Подстановка:** замените `CONNECTIONS_METRIC` на реальное имя (например `postgres_stat_database_numbackends`, `odyssey_connections_total` или аналог из вашего экспортера).

**Unit:** short (штуки).

---

## Кратко: что подставить

| График              | Что подставить в запросе |
|---------------------|---------------------------|
| Загрузка ЦП         | Ничего, запрос готов.     |
| Загрузка ОЗУ        | В Explore найти метрику с `memory`/`ram`, подставить вместо `MEMORY_METRIC`. |
| Место на диске      | Найти метрику с `disk`/`filesystem`, подставить вместо `DISK_USED_METRIC`. |
| Доступность         | Ничего, запрос готов.     |
| Подключения         | Найти метрику с `connection`/`numbackends`, подставить вместо `CONNECTIONS_METRIC`. |

Если какой-то метрики нет в экспорте, в Grafana **Explore** (источник Prometheus) выполните:

```promql
{job="yandex-managed-postgresql", cid="c9qtmqmnbmkqhpgrjoa8"}
```

и по списку имён выберите подходящую метрику для памяти, диска или подключений.
