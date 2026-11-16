# Заполнение Data Source PostgreSQL (Yandex Cloud) в Grafana

Данные у вас:
- **Host (replica):** `c-c9qtmqmnbmkqhpgrjoa8.ro.mdb.yandexcloud.net`
- **Port:** `6432`
- **Database:** `core`
- **User:** `grafana_user`
- **CA-сертификат:** https://storage.yandexcloud.net/cloud-certs/CA.pem

---

## 1. Поле Host

В интерфейсе Grafana порт часто задаётся **в одном поле с хостом** в формате `host:port`.

**Укажите в поле Host:**
```text
c-c9qtmqmnbmkqhpgrjoa8.ro.mdb.yandexcloud.net:6432
```

Не обрезайте имя хоста — должно быть полное, с портом через двоеточие.

---

## 2. Database и User

- **Database:** `core` (у вас уже указано).
- **User:** `grafana_user` (у вас уже указано).
- **Password:** пароль вам должен был выдать тот, кто создал пользователя. Если написано "configured" — пароль уже сохранён; если подключаться не будет — нажмите **Reset** и введите пароль заново.

---

## 3. TLS/SSL и CA-сертификат

У вас включено **TLS/SSL Mode: verify-full** и **TLS/SSL Method: File system path** — для Yandex Cloud это подходит.

**Что сделать:**

1. Скачайте CA-сертификат:
   - https://storage.yandexcloud.net/cloud-certs/CA.pem

2. Положите файл **на сервер, где крутится Grafana** (90.156.204.132), например:
   ```text
   /etc/grafana/ssl/CA.pem
   ```
   или
   ```text
   /var/lib/grafana/ssl/CA.pem
   ```

3. Права доступа (пользователь Grafana должен читать файл):
   ```bash
   sudo chown grafana:grafana /etc/grafana/ssl/CA.pem
   sudo chmod 600 /etc/grafana/ssl/CA.pem
   ```
   (подставьте свой путь и пользователя, под которым запущена Grafana).

4. В форме источника данных в поле **TLS/SSL Root Certificate** укажите **этот путь к файлу**, например:
   ```text
   /etc/grafana/ssl/CA.pem
   ```

5. **TLS/SSL Client Certificate** и **TLS/SSL Client Key** для доступа к Yandex Cloud PostgreSQL обычно **не нужны** (это для взаимной аутентификации). Оставьте их пустыми, если форма позволяет. Если Grafana требует заполнить — попробуйте переключить **TLS/SSL Method** на **Certificate content** и вставить только содержимое CA.pem в поле Root Certificate (тогда путь к файлу на диске не нужен).

---

## 4. Сохранение и проверка

- Нажмите **Save & test**.
- Если тест прошёл — источник готов к использованию.
- Если ошибка «connection refused» — проверьте, что с 90.156.204.132 открыт доступ до `c-c9qtmqmnbmkqhpgrjoa8.ro.mdb.yandexcloud.net:6432` (файрвол, список разрешённых IP в настройках кластера Yandex Cloud).
- Если ошибка по SSL — проверьте путь к CA.pem и права на файл на сервере Grafana.

---

## Краткий чеклист

| Поле | Значение |
|------|----------|
| **Name** | PostgreSQL (или любое имя) |
| **Host** | `c-c9qtmqmnbmkqhpgrjoa8.ro.mdb.yandexcloud.net:6432` |
| **Database** | `core` |
| **User** | `grafana_user` |
| **Password** | пароль от учётной записи |
| **TLS/SSL Mode** | `verify-full` |
| **TLS/SSL Method** | File system path |
| **TLS/SSL Root Certificate** | путь к CA.pem на сервере Grafana, например `/etc/grafana/ssl/CA.pem` |
| **TLS/SSL Client Certificate** | оставить пустым |
| **TLS/SSL Client Key** | оставить пустым |
