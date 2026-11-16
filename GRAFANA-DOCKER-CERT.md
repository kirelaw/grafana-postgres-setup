# Сертификат CA для Grafana в Docker

Grafana запущена в контейнере `grafana-grafana-1`. Чтобы она видела CA.pem, файл нужно положить на хост и смонтировать в контейнер.

---

## 1. Куда положить на сервере

Если нет прав на `/opt`, используйте **домашний каталог** (без sudo):

```text
~/grafana-ssl/CA.pem
```

или полный путь: `/home/app_user/grafana-ssl/CA.pem`.

Монтируем эту папку в контейнер (например, в `/etc/grafana/ssl`), тогда в настройках Data Source в Grafana указываем путь **внутри контейнера**: `/etc/grafana/ssl/CA.pem`.

---

## 2. Команды на сервере (один раз)

Подключитесь к серверу и выполните (sudo не нужен):

```bash
mkdir -p ~/grafana-ssl
chmod 700 ~/grafana-ssl
```

Дальше нужно смонтировать `~/grafana-ssl` (или `/home/app_user/grafana-ssl`) в контейнер Grafana (см. шаг 4).

---

## 3. Копирование CA.pem с Mac на сервер

**На Mac** (в каталоге, где лежит скачанный `CA.pem`):

```bash
# скачать сертификат, если ещё не скачан
curl -o CA.pem https://storage.yandexcloud.net/cloud-certs/CA.pem

# скопировать на сервер в нужное место (в домашний каталог — без прав в /opt)
scp CA.pem app_user@90.156.204.132:~/grafana-ssl/
```

Если `CA.pem` уже лежит в другой папке, укажите полный путь:

```bash
scp /путь/к/CA.pem app_user@90.156.204.132:~/grafana-ssl/
```

После копирования на сервере проверьте:

```bash
ls -la ~/grafana-ssl/CA.pem
```

---

## 4. Монтирование папки в контейнер Grafana

Контейнер должен видеть `/opt/grafana/ssl` с хоста. Варианты:

### Вариант A: Docker Compose (предпочтительно)

Найдите проект с Grafana (например, каталог с `docker-compose.yml`, где описан сервис `grafana`). В секции `grafana` добавьте volume:

```yaml
services:
  grafana:
    image: grafana/grafana:9.4.7
    volumes:
      # существующие тома не трогаем, добавляем только:
      - /home/app_user/grafana-ssl:/etc/grafana/ssl:ro
    # ... остальное без изменений
```

Перезапуск:

```bash
docker compose down
docker compose up -d
# или, если контейнер называется иначе:
docker compose up -d grafana
```

### Вариант B: Без правки compose — временно через docker cp

Если нет доступа к compose или не хотите его менять:

```bash
# на сервере: создать каталог внутри контейнера и скопировать файл
docker exec grafana-grafana-1 mkdir -p /etc/grafana/ssl
docker cp ~/grafana-ssl/CA.pem grafana-grafana-1:/etc/grafana/ssl/CA.pem
```

Минус: при пересоздании контейнера (`docker compose up -d --force-recreate` или обновление образа) файл пропадёт. Для постоянной работы лучше Вариант A.

---

## 5. Что указать в Grafana

В настройках Data Source PostgreSQL → **TLS/SSL Root Certificate** укажите путь **внутри контейнера**:

```text
/etc/grafana/ssl/CA.pem
```

Сохраните и нажмите **Save & test**.

---

## Кратко: с Mac одной цепочкой

На Mac (если есть `curl` и `scp`):

```bash
curl -sS -o /tmp/CA.pem https://storage.yandexcloud.net/cloud-certs/CA.pem && \
scp /tmp/CA.pem app_user@90.156.204.132:~/grafana-ssl/
```

Перед этим на сервере один раз создайте каталог: `mkdir -p ~/grafana-ssl`. Затем добавьте volume в контейнер Grafana на эту папку (или используйте `docker cp` по инструкции выше).
