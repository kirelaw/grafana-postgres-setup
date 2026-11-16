# Автоматическое обновление IAM-токена для экспортера

IAM-токен в Yandex Cloud **всегда временный** (порядка 12 часов). Постоянного «бессрочного» токена нет. Чтобы не обновлять его вручную, нужно один раз настроить **авторизованный ключ** сервисного аккаунта и **скрипт + cron** на сервере.

Идея: на сервере лежит ключ (JSON). Раз в 6–10 часов cron запускает скрипт, который по ключу получает новый IAM-токен и перезапускает контейнер экспортера с этим токеном.

**Если на сервере `yc iam create-token --service-account-key-file=...` выдаёт `unknown flag`** — используйте **Вариант 1 (Python)** ниже. Если новая версия `yc` с поддержкой ключа установлена — можно использовать Вариант 2 (yc).

---

## Вариант 1: Python-скрипт по ключу (рекомендуется, если yc без поддержки ключа)

На сервере не нужен актуальный `yc` — только Python 3 и зависимости. Токен получается по ключу через API Yandex Cloud.

### 1. Создать авторизованный ключ для сервисного аккаунта

1. Консоль Yandex Cloud: **Управление доступом** → **Сервисные аккаунты** → выберите **postgre-grafana**.
2. Вкладка **Авторизованные ключи** → **Создать авторизованный ключ**.
3. Сохраните JSON-файл (один раз). В нём поля: `id`, `service_account_id`, `private_key`, `public_key`, `created_at`. **Файл не коммитить в git и не отдавать третьим лицам.**

### 2. Положить ключ и скрипты на сервер

С Mac скопировать ключ и скрипты:

```bash
scp /путь/к/authorized-key.json app_user@90.156.204.132:~/yandex-exporter/yc-sa-key.json
scp /Users/kirelaw/Projects/grafana-postgres-setup/scripts/get_iam_token.py app_user@90.156.204.132:~/yandex-exporter/
scp /Users/kirelaw/Projects/grafana-postgres-setup/scripts/requirements-token.txt app_user@90.156.204.132:~/yandex-exporter/
```

На сервере:

```bash
chmod 600 ~/yandex-exporter/yc-sa-key.json
# Устанавливать от пользователя app_user, БЕЗ sudo — иначе пакеты попадут в окружение root и Python от app_user их не увидит:
pip3 install --user -r ~/yandex-exporter/requirements-token.txt
# или: pip3 install --user pyjwt[crypto] requests
```

### 3. Скрипт refresh-token.sh (вызов Python + перезапуск контейнера)

На сервере создайте или замените содержимое `~/yandex-exporter/refresh-token.sh`:

```bash
#!/bin/bash
set -e
DIR=/home/app_user/yandex-exporter
KEY_FILE="$DIR/yc-sa-key.json"
cd "$DIR"

export YC_FOLDER_ID="b1gk2vjurfataidm7o29"
export YC_TOKEN=$(python3 "$DIR/get_iam_token.py" "$KEY_FILE")

docker compose up -d --force-recreate
```

Сделать исполняемым:

```bash
chmod +x ~/yandex-exporter/refresh-token.sh
```

Проверка вручную:

```bash
~/yandex-exporter/refresh-token.sh
```

Если после установки `python3 get_iam_token.py` выдаёт «ModuleNotFoundError: No module named 'requests'» — пакеты установлены не тому пользователю. Устанавливайте **без sudo**: `pip3 install --user -r ~/yandex-exporter/requirements-token.txt` (от app_user). Если Python из venv или `~/.local/bin`, в скрипте можно указать полный путь к `python3`.

### 4. Cron — запуск раз в 6 часов

```bash
crontab -e
```

Добавьте:

```
0 */6 * * * /home/app_user/yandex-exporter/refresh-token.sh >> /home/app_user/yandex-exporter/refresh-token.log 2>&1
```

---

## Вариант 2: Yandex CLI (yc) на сервере + ключ SA

Работает только если установлена **новая** версия `yc`, в которой есть флаг `--service-account-key-file`. Проверка:

```bash
yc iam create-token --service-account-key-file=/home/app_user/yandex-exporter/yc-sa-key.json
```

Если команда вернула токен (`t1.9eu...`), в `refresh-token.sh` можно использовать её вместо Python:

```bash
#!/bin/bash
set -e
DIR=/home/app_user/yandex-exporter
KEY_FILE="$DIR/yc-sa-key.json"
cd "$DIR"
export YC_FOLDER_ID="b1gk2vjurfataidm7o29"
export YC_TOKEN=$(yc iam create-token --service-account-key-file="$KEY_FILE")
docker compose up -d --force-recreate
```

Обновить yc на сервере (если нужно): <https://yandex.cloud/en/docs/cli/quickstart> — установочный скрипт для Linux.

---

## Безопасность

- Файл ключа (`yc-sa-key.json` или `authorized-key.json`) храните только на сервере, права `chmod 600`, не кладите в git и не отправляйте по почте/чату.
- Логи скрипта (`refresh-token.log`) не должны содержать сам токен; при желании в скрипте не логируйте `YC_TOKEN`.

---

## Краткий чеклист (вариант 1 — Python)

| Шаг | Действие |
|-----|-----------|
| 1 | В консоли Yandex: создать авторизованный ключ для **postgre-grafana**, скачать JSON |
| 2 | Скопировать ключ и файлы `get_iam_token.py`, `requirements-token.txt` на сервер в `~/yandex-exporter/` |
| 3 | На сервере: `chmod 600 yc-sa-key.json`, `pip install --user -r requirements-token.txt` |
| 4 | Создать `refresh-token.sh` (вызов `get_iam_token.py` + `docker compose up -d --force-recreate`) |
| 5 | Запустить `refresh-token.sh` вручную, проверить target в Prometheus UP |
| 6 | Добавить в cron запуск скрипта каждые 6 часов |

После этого вручную обновлять токен каждые 12 часов не нужно.
