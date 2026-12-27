# Лабораторная работа № 1. Loki + Zabbix + Grafana

**Дисциплина:** Администрирование компьютерных сетей

**Тема:** Логирование и мониторинг тестового сервиса Nextcloud

**Выполнили:**

- Малыхин Никита — К3341
- Суховаров Максим — К3340
- Сергеев Андрей
- Стахурский Константин — К3340

**Дата выполнения:** 26 декабря 2026 года

## 1. Цель работы

В этой работе нужно развернуть Nextcloud в Docker, настроить сбор логов через Promtail и Loki, а также мониторинг состояния сервиса через Zabbix. Результаты нужно вывести в Grafana и проверить, как система реагирует на изменение состояния Nextcloud.

## 2. Развёртывание сервисов и настройка Nextcloud

Работу выполняли на macOS с Apple Silicon, в Docker Desktop 4.48.0 (Docker Engine 28.5.1, Compose 2.40.2). Запустили проект `lab1-monitoring` и проверили состояние контейнеров. Все семь сервисов запустились на `linux/arm64` и на момент проверки работали без перезапусков. Порты 3000, 3100, 8080, 8082 и 10051 открыли только на `127.0.0.1`, чтобы сервисы были доступны с нашего компьютера. С другими контейнерами, в том числе из ЛР № 3, конфликтов не было.

![Проверка Docker Compose](screenshots/compose-status.png)

*Рисунок 1. Проверка Compose, семь работающих сервисов и публикация портов.*

Установили Nextcloud 29.0.6 с базой SQLite. Для конфигурации используется том `nextcloud_html`, для данных и логов — `nextcloud_data`. Через `occ` добавили `nextcloud` и `127.0.0.1` в `trusted_domains`, чтобы к сервису можно было обращаться как с хоста, так и из Docker-сети.

Проверили `/status.php` с компьютера и из контейнера Zabbix Server. В обоих случаях получили HTTP 200. По полям `installed: true`, `maintenance: false` и `needsDbUpgrade: false` видно, что Nextcloud установлен, режим обслуживания выключен и обновления базы не требуется.

![Веб-интерфейс Nextcloud](screenshots/nextcloud-files.png)

*Рисунок 2. Веб-интерфейс Nextcloud после входа администратора.*

## 3. Логирование через Promtail и Loki

Nextcloud записывает логи в файл `/var/www/html/data/nextcloud.log`. Мы подключили том `nextcloud_data` к Promtail, поэтому ему доступен тот же файл по пути `/opt/nc_data/nextcloud.log`. Promtail читает новые записи и отправляет их в Loki с меткой `job=nextcloud_logs`. Проверили, что оба сервиса готовы: получили HTTP 200.

![Проверка журнала Nextcloud и Promtail](screenshots/nextcloud-promtail.png)

*Рисунок 3. Общий том, начало чтения файла и исходная позиция Promtail.*

Чтобы проверить сбор логов, отправили три WebDAV-запроса с несуществующими именами пользователей. Ожидаемо получили HTTP 401, а в журнале появились три записи `Login failed`. В файле стало 6 строк вместо 3. По позиции чтения Promtail (с 1201 до 2281 байта) видно, что он прочитал новые данные.

Запрос LogQL:

```logql
{job="nextcloud_logs"}
```

За время теста по запросу получили один поток и три записи. Сравнили их с файлом Nextcloud: все три записи JSON совпали. В логах Promtail ошибок отправки за это время не было.

![Ответ Loki](screenshots/loki-query.png)

*Рисунок 4. Ответ Loki с тремя исходными событиями Nextcloud.*

## 4. Мониторинг через Zabbix и проверка триггера

Дальше настроили Zabbix 6.4.21. Импортировали [template.yml](template.yml), создали хост `nextcloud` в группе Applications и привязали к нему шаблон `Template Nextcloud Status`. HTTP Agent обращается к `http://{HOST.HOST}/status.php` каждые 30 секунд. По полю `$.body.maintenance` определяем состояние: если там `false`, то `healthy`, если `true` — `unhealthy`.

Для проверки триггера включили режим обслуживания Nextcloud. Дождались появления проблемы в Zabbix, затем выключили режим:

```bash
docker compose exec -u www-data nextcloud php occ maintenance:mode --on
docker compose exec -u www-data nextcloud php occ maintenance:mode --off
```

Получили следующие результаты:

| Время (UTC+07:00) | Latest data | Результат проверки |
| --- | --- | --- |
| 23:04:01 | `healthy` | Исходное состояние |
| 23:05:01 | `unhealthy` | PROBLEM, важность High, событие № 26 |
| 23:05:32 | `healthy` | RESOLVED, событие восстановления № 27 |

![Latest data: unhealthy](screenshots/zabbix-unhealthy.png)

*Рисунок 5. Latest data показывает unhealthy для хоста nextcloud.*

![Активная проблема Zabbix](screenshots/zabbix-problem-active.png)

*Рисунок 6. В Zabbix появилась проблема с важностью High.*

![Закрытая проблема Zabbix](screenshots/zabbix-problem-resolved.png)

*Рисунок 7. Та же проблема получила статус RESOLVED. Интерфейс Zabbix показывает UTC.*

## 5. Подключение источников данных в Grafana

Для подключения Zabbix в Grafana 11.2.0 установили плагин версии 4.6.1. Проверили, что на Apple Silicon работает его ARM64-версия (`gpx_zabbix-datasource_linux_arm64`). При подключении возникла проблема: плагин передавал `params: null` в метод `apiinfo.version`, а Zabbix такой параметр не принимал. Исправили это в образе Zabbix Web, заменяя `null` на `[]` только в данном запросе. Проверку доступа к другим методам не меняли.

После этого подключили оба источника данных:

| Источник | Внутренний URL | Save & Test |
| --- | --- | --- |
| Loki | `http://loki:3100` | Подключение успешно |
| Zabbix | `http://zabbix-web:8080/api_jsonrpc.php` | API 6.4.21, OK |

![Save & Test Loki](screenshots/loki-connection.png)

![Save & Test Zabbix](screenshots/zabbix-connection.png)

*Рисунок 8. Сообщения Save & Test для Loki и Zabbix.*

## 6. Эксперименты с запросами

В Grafana Explore попробовали несколько запросов LogQL. Во всех трёх случаях использовали один и тот же час:

- Все логи Nextcloud — 6 записей.

  ```logql
  {job="nextcloud_logs"}
  ```

- Фильтр по отказам входа — 3 записи.

  ```logql
  {job="nextcloud_logs"} |= "Login failed"
  ```

- Разбор JSON и фильтр по HTTP-методу GET — 3 записи.

  ```logql
  {job="nextcloud_logs"} | json | method = "GET"
  ```

Для Zabbix в Explore выбрали Text → Applications → nextcloud → «Состояние Nextcloud». Последнее значение в 23:19:01 было `healthy`. В истории получили четыре измерения, по которым видно, как состояние менялось с `healthy` на `unhealthy` и обратно. Результаты Zabbix сверили с API, а логи из Loki — с исходным файлом Nextcloud.

![История состояния в Grafana Explore](screenshots/zabbix-history.png)

*Рисунок 9. Таблица из четырёх измерений в Grafana Explore.*

## 7. Создание двух дашбордов

### Состояние Nextcloud

Для первого дашборда выбрали панель Stat с источником Zabbix. Она показывает последнее непустое значение за 15 минут и обновляется каждые 10 секунд. Снова включили режим обслуживания: панель стала красной. Когда выключили режим, она вернулась к зелёному цвету. Страницу при этом не перезагружали. В Zabbix получили `unhealthy` в 23:26:01 и `healthy` в 23:26:31.

![Красный unhealthy](screenshots/dashboard-unhealthy.png)

![Зелёный healthy после восстановления](screenshots/dashboard-healthy.png)

*Рисунок 10. Красный unhealthy при обслуживании и зелёный healthy после выключения режима.*

### Журнал Nextcloud

Для второго дашборда использовали панель Table с источником Loki. В таблице оставили два столбца: время и текст сообщения. За выбранные 24 часа получили шесть записей, которые совпали с журналом Nextcloud.

```logql
{job="nextcloud_logs"} | json message="message" | line_format "{{.message}}"
```

![Таблица логов Nextcloud](screenshots/dashboard-logs.png)

*Рисунок 11. Таблица с шестью записями Nextcloud.*

Оба дашборда экспортировали в JSON:

- [Состояние Nextcloud](dashboards/nextcloud-status.json).
- [Журнал Nextcloud](dashboards/nextcloud-logs.json).

Проверили и форму импорта: Grafana распознала оба файла и предложила выбрать соответствующий источник данных.

## 8. Ответы на контрольные вопросы

### Чем SLO отличается от SLA?

SLO — это цель, которую ставим для работы сервиса. Например, сервис должен быть доступен 99,9 % времени за месяц. SLA — это соглашение с клиентом, в котором уже прописаны обязательства и то, что будет, если их не выполнить (например, компенсация).

Источник: [Google SRE, Service Level Objectives](https://sre.google/sre-book/service-level-objectives/).

### Чем инкрементальный бэкап отличается от дифференциального?

Инкрементальный бэкап хранит изменения с момента предыдущего бэкапа. Чтобы восстановить данные, нужна полная копия и все инкрементальные копии до нужного момента.

Дифференциальный бэкап хранит все изменения с момента последней полной копии. Для восстановления достаточно полной копии и нужной дифференциальной.

Источник: [IBM, Backup and Restore](https://www.ibm.com/think/topics/backup-and-restore).

### В чём разница между мониторингом и observability?

Мониторинг нужен, чтобы следить за известными показателями и замечать, когда что-то идёт не так. Observability (наблюдаемость) позволяет понять, что происходит внутри системы, по её метрикам, логам и трассировкам. Например, с помощью мониторинга можно заметить ошибку, а наблюдаемость помогает выяснить её причину, даже если заранее не знали, что именно искать.

Источник: [OpenTelemetry, Observability Primer](https://opentelemetry.io/docs/concepts/observability-primer/).

## 9. Вывод

В итоге настроили сбор логов Nextcloud через Promtail и Loki и мониторинг через Zabbix. На тестовых событиях проверили, что логи доходят до Loki, а при включении режима обслуживания Zabbix сообщает о проблеме и закрывает её после восстановления. В Grafana сделали два дашборда: с состоянием сервиса и таблицей логов. После проверки вернули Nextcloud в обычный режим работы.

## Воспроизведение работы

### Запуск проекта

Проверено на Apple Silicon с Docker Desktop 4.48.0, Docker Engine 28.5.1 и Compose 2.40.2. Все семь сервисов работают на `linux/arm64`. Публикация портов ограничена адресом `127.0.0.1`.

Из каталога с `docker-compose.yml` проверьте Docker и отсутствие конфликтов портов:

```bash
docker version
docker compose version
for port in 3000 3100 8080 8082 10051; do
  lsof -nP -iTCP:$port -sTCP:LISTEN
done
```

При первом запуске с новыми томами создайте локальный `.env` для PostgreSQL. Его формат указан в [шаблоне .env.example](.env.example).

```bash
test -e .env || (
  umask 077
  python3 -c 'import secrets; print("ZABBIX_DB_PASSWORD=" + secrets.token_urlsafe(24))' > .env
)
docker compose config --quiet
docker compose up -d --build --wait --wait-timeout 180
docker compose ps
```

Для существующего тома PostgreSQL используйте в `.env` прежнее значение `ZABBIX_DB_PASSWORD`. При сборке Compose создаёт образ Zabbix Web из [zabbix-web/Dockerfile](zabbix-web/Dockerfile). Файлы конфигурации Nextcloud сохраняются в `nextcloud_html`, данные и журнал - в `nextcloud_data`. Promtail подключает `nextcloud_data` только для чтения.

| Сервис | Адрес с хоста |
| --- | --- |
| Nextcloud | [http://127.0.0.1:8080](http://127.0.0.1:8080) |
| Grafana | [http://127.0.0.1:3000](http://127.0.0.1:3000) |
| Zabbix Web | [http://127.0.0.1:8082](http://127.0.0.1:8082) |
| Zabbix Server | `127.0.0.1:10051` (TCP) |
| Loki | [http://127.0.0.1:3100/ready](http://127.0.0.1:3100/ready) |

### Настройка Nextcloud и проверка журналов

В веб-интерфейсе Nextcloud создайте администратора и выберите SQLite. Затем разрешите обращение из Docker-сети по имени `nextcloud`:

```bash
docker compose exec -u www-data nextcloud php occ config:system:set trusted_domains 1 --value=nextcloud
docker compose exec -u www-data nextcloud php occ config:system:set trusted_domains 2 --value=127.0.0.1
docker compose exec -u www-data nextcloud php occ config:system:get dbtype
docker compose exec -u www-data nextcloud php occ config:system:get trusted_domains
curl -fsS http://127.0.0.1:8080/status.php
```

Для SQLite команда возвращает `sqlite3`. В штатном режиме `status.php` отвечает HTTP 200 и содержит `installed: true`, `maintenance: false`, `needsDbUpgrade: false`.

Promtail автоматически находит журнал в общем томе. Проверьте появление `nextcloud.log` и запуск чтения в журнале Promtail:

```bash
docker compose exec nextcloud ls -l /var/www/html/data/nextcloud.log
docker compose exec promtail cat /tmp/promtail/positions.yml
docker compose logs --no-color promtail | grep -F '/opt/nc_data/nextcloud.log'
curl -fsS http://127.0.0.1:3100/ready
curl -fsSG http://127.0.0.1:3100/loki/api/v1/query_range \
  --data-urlencode 'query={job="nextcloud_logs"}' \
  --data-urlencode 'limit=10'
```

Для проверки новых записей выполните, например, WebDAV-запрос с заведомо несуществующим тестовым именем. Nextcloud отклоняет его с HTTP 401 и записывает событие `Login failed`.

### Мониторинг в Zabbix

1. Откройте Zabbix Web и войдите под локальной учётной записью Zabbix. Для новой установки порядок первого входа указан в [документации Zabbix 6.4](https://www.zabbix.com/documentation/6.4/en/manual/quickstart/login).
2. В **Data collection → Templates → Import** импортируйте [template.yml](template.yml).
3. В **Data collection → Hosts** создайте хост с техническим именем `nextcloud` в группе **Applications** и привяжите **Template Nextcloud Status**. Для HTTP Agent интерфейс агента не нужен.
4. В **Monitoring → Latest data** дождитесь `healthy`. Интервал опроса `status.php` составляет 30 секунд.
5. Включите режим обслуживания. Убедитесь, что появилось `unhealthy`, а в **Monitoring → Problems** открылось событие **High**.

```bash
docker compose exec -u www-data nextcloud php occ maintenance:mode --on
```

Затем выключите обслуживание и проверьте возврат к `healthy` и закрытие события:

```bash
docker compose exec -u www-data nextcloud php occ maintenance:mode --off
```

### Источники данных и запросы Grafana

**Совместимость Zabbix.** Плагин `alexanderzobnin-zabbix-app` 4.6.1 передаёт `params: null` в вызове `apiinfo.version`. Zabbix 6.4.21 требует массив или объект. При сборке [zabbix-web/Dockerfile](zabbix-web/Dockerfile) добавляет преобразование `null` в `[]` только для этого вызова. Проверка параметров остальных методов и аутентификация сохранены. Адрес API остаётся прежним.

Установите плагин в том Grafana и перезапустите контейнер Grafana:

```bash
docker compose exec grafana grafana cli plugins install alexanderzobnin-zabbix-app 4.6.1
docker compose restart grafana
```

Войдите в Grafana. Для новой установки см. [инструкцию первого входа](https://grafana.com/docs/grafana/latest/setup-grafana/sign-in-to-grafana/). В **Administration → Plugins and data → Plugins** откройте Zabbix и нажмите **Enable**. В **Connections → Data sources** добавьте источники:

| Тип | URL внутри Docker-сети | Настройка |
| --- | --- | --- |
| Loki | `http://loki:3100` | Без аутентификации для локальной лаборатории |
| Zabbix | `http://zabbix-web:8080/api_jsonrpc.php` | **User and password**, данные вашей учётной записи Zabbix |

Для каждого источника нажмите **Save & Test**. В Grafana Explore выберите диапазон со временем тестовых событий и выполните запросы LogQL из раздела 6 отчёта.

Для проверки Zabbix используйте запрос **Text** с группой **Applications**, хостом `nextcloud` и элементом **Состояние Nextcloud**. Для текущего состояния выберите недавний интервал, для истории - интервал проверки режима обслуживания.

### Импорт дашбордов

1. Сначала подключите источники данных и убедитесь, что **Save & Test** проходит для обоих.
2. В **Dashboards → New → Import** загрузите [nextcloud-status.json](dashboards/nextcloud-status.json). В форме сопоставьте **Zabbix** с локальным источником Zabbix и нажмите **Import**. Панель Stat показывает последнее значение, обновляется раз в 10 секунд и окрашивает фон в зелёный для `healthy` и в красный для `unhealthy`.
3. Импортируйте [nextcloud-logs.json](dashboards/nextcloud-logs.json) и выберите источник **Loki**. Панель Table показывает **Время** и **Сообщение** из журнала Nextcloud.
4. Если Grafana сообщает о совпадении UID, используйте **Change uid** для отдельной копии либо подтверждайте замещение только при намеренном обновлении существующего дашборда.

Экспортированные JSON используют выбор источника при импорте. Для воспроизведения красного Stat временно включите обслуживание Nextcloud, а для появления строк в таблице сгенерируйте новые события после установки.

Для диагностики используйте `docker compose ps -a` и `docker compose logs --tail=100`. Команды `docker compose stop` и `docker compose start` сохраняют тома и данные проекта.
