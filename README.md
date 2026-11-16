# Grafana + PostgreSQL (Yandex Cloud)

Подключение кластера PostgreSQL из Yandex Cloud к Grafana на сервере **90.156.204.132**.

---

## Важно: два разных сценария

| Что нужно | Решение | Нужен ли Prometheus? |
|-----------|---------|------------------------|
| **Графики по данным из таблиц** (отчёты, бизнес-метрики, любые SQL-запросы) | Grafana → PostgreSQL напрямую | **Нет** |
| **Метрики самого PostgreSQL** (подключения, QPS, размер БД, репликация) | postgres_exporter → Prometheus → Grafana | **Да** |

**Чаще всего нужен первый вариант** — тогда Prometheus не требуется.

---

## Вариант 1: Простое решение — PostgreSQL как источник данных в Grafana (рекомендуется)

Grafana умеет подключаться к PostgreSQL **напрямую**. Плагин встроен, ничего ставить не нужно.

### Шаги

1. **Сеть**  
   Убедиться, что с сервера Grafana (90.156.204.132) есть доступ к хосту/порту кластера PostgreSQL в Yandex Cloud (обычно через VPN, peering или белый список IP в настройках кластера).

2. **Пользователь в PostgreSQL** (рекомендация по безопасности):
   ```sql
   CREATE USER grafanareader WITH PASSWORD 'ваш_пароль';
   GRANT USAGE ON SCHEMA public TO grafanareader;
   GRANT SELECT ON ALL TABLES IN SCHEMA public TO grafanareader;
   ```

3. **В Grafana**  
   - **Connections** → **Add new connection** → **PostgreSQL**  
   - Заполнить:
     - **Host:** хост кластера (из консоли Yandex Cloud, например `c-xxx.rw.mdb.yandexcloud.net`)
     - **Port:** 6432 (Managed Service) или 5432
     - **Database:** имя БД
     - **User / Password:** пользователь с правами только на SELECT
   - При необходимости включить **TLS/SSL** (для Yandex Cloud обычно нужно).
   - **Save & test**.

4. **Дашборды**  
   Создавать панели с запросами к этому источнику: в панели выбрать источник PostgreSQL и писать SQL (в том числе с переменными времени `$__timeFrom`, `$__timeTo` для графиков по времени).

### Provisioning (опционально, для CI/CD)

Если хотите хранить конфиг источника в коде (например, рядом с репозиторием Prometheus), можно использовать [provisioning Grafana](https://grafana.com/docs/grafana/latest/administration/provisioning/#datasources).  
Пример лежит в этом репозитории: `provisioning/datasources/postgres-yandex.example.yaml`.  
Скопируйте в `postgres-yandex.yaml`, подставьте реальные хост/пароль и укажите в конфиге Grafana:

```yaml
datasources:
  - name: provisioning
    type: yaml
    options:
      path: /path/to/grafana-postgres-setup/provisioning/datasources
```

Пароль лучше не коммитить: использовать переменные окружения или секреты в GitLab CI.

---

## Вариант 2: Метрики PostgreSQL через Prometheus (postgres_exporter)

Нужен только если вы хотите видеть в Grafana **метрики СУБД**: число подключений, запросы в секунду, размер таблиц, репликация и т.д.

Схема:

```
PostgreSQL (Yandex Cloud) ← postgres_exporter (собирает метрики)
                                    ↓
                            Prometheus (скрейпит /metrics)
                                    ↓
                            Grafana (дашборды по Prometheus)
```

### Что сделать

1. **postgres_exporter**  
   Запустить рядом с доступом к PostgreSQL (на сервере с Grafana/Prometheus или в сети с доступом к кластеру).  
   - Официальный экспортер: [prometheus-community/postgres_exporter](https://github.com/prometheus-community/postgres_exporter)  
   - Переменная для строки подключения, например:  
     `DATA_SOURCE_NAME="postgresql://user:password@host:5432/dbname?sslmode=require"`

2. **Prometheus**  
   В конфиг Prometheus (у вас уже есть CI/CD: `git@git.nebusfinance.ru:monitoring/prometheus.git`) добавить job для postgres_exporter, например:

   ```yaml
   scrape_configs:
     - job_name: 'postgres-yandex'
       static_configs:
         - targets: ['localhost:9187']   # или хост:порт где крутится exporter
   ```

   После деплоя конфига Prometheus начнёт собирать метрики с экспортера.

3. **Grafana**  
   Источник данных Prometheus у вас уже есть. Импортировать готовый дашборд для PostgreSQL, например:
   - [PostgreSQL Overview](https://grafana.com/grafana/dashboards/9628) (ID: 9628)  
   - или [Postgresql Database](https://grafana.com/grafana/dashboards/6742) (ID: 6742).

Если postgres_exporter будет стоять не на том же хосте, что Prometheus, нужно обеспечить сетевой доступ с Prometheus до порта экспортера (обычно 9187).

---

## Итог

- **Нужны графики по данным из БД (таблицы, отчёты)** → подключайте PostgreSQL в Grafana как источник данных (Вариант 1). Prometheus не нужен.
- **Нужны графики по метрикам самой СУБД** → ставьте postgres_exporter, добавьте job в Prometheus, в Grafana используйте дашборды по Prometheus (Вариант 2).

Репозиторий Prometheus (`git@git.nebusfinance.ru:monitoring/prometheus.git`) имеет смысл трогать только для Варианта 2 (добавление scrape job для postgres_exporter).
