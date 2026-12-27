# Лабораторная работа № 3. HA Postgres Cluster

**Дисциплина:** Администрирование компьютерных сетей

**Вариант:** 2 с автоматическим зачётом

**Выполнили:**

- Малыхин Никита — К3341
- Суховаров Максим — К3340
- Сергеев Андрей
- Стахурский Константин — К3340

**Дата выполнения:** 26 декабря 2026 года

**Повторная проверка:** 27 декабря 2026 года. Измерения и скриншоты ниже получены в отдельном проекте Docker Compose `lab03-netadmin-proof` с новыми томами.

## 1. Цель работы

Нужно собрать кластер из двух узлов PostgreSQL и настроить автоматическое переключение при отказе лидера. В нашем варианте также необходимо проверить, что после запуска выключенного узла он получит все данные, которые были записаны без него.

## 2. Развёртывание PostgreSQL, Patroni и ZooKeeper

Через Docker Compose запустили два узла PostgreSQL 15.20 с Patroni 5.0.0 и ZooKeeper 3.8.4 (образ Confluent 7.7.1). ZooKeeper установил сеанс клиента. `pg-slave` стал лидером, а `pg-master` перешёл в состояние `Replica / streaming` на линии времени 1.

Настроили асинхронную потоковую репликацию и постоянные физические слоты, чтобы сохранять WAL для отключённого узла. Вместо старого параметра `wal_keep_segments` в PostgreSQL 15 использовали `wal_keep_size: 128MB`.

![Развёртывание кластера](screenshots/02-deployment.jpg)

*Рисунок 1. Вывод Docker Compose, проверки ZooKeeper, patronictl и запроса к pg_stat_replication.*

## 3. Проверка репликации и режима read-only

Для проверки репликации на лидере `pg-slave` создали таблицу `public.lab03_orders` с полями `id`, `item` и `quantity`. Добавили три строки с ID 1, 2 и 3. Затем подключились напрямую к реплике `pg-master` через psql и получили те же три строки.

Реплика применила WAL до позиции `0/302B520`. Попробовали добавить строку с ID 4 прямо на реплике. PostgreSQL вернул SQLSTATE `25006` и отклонил INSERT в режиме только для чтения. После этой попытки на обоих узлах остались по три строки.

![Репликация и проверка режима read-only](screenshots/03-read-only.jpg)

*Рисунок 2. Вывод psql: три строки на реплике и ошибка SQLSTATE 25006 при INSERT.*

## 4. Настройка HAProxy

Проверили HAProxy 3.0.33 как единый адрес подключения к текущему лидеру. В штатной конфигурации с хоста используются порты 5432 для PostgreSQL и 7001 для статистики. В отдельном стенде использовали порты 15432 и 17001, а SQL-запросы выполняли внутри Docker-сети через `haproxy:5432`.

HAProxy обращается к `GET /primary` на порту 8008 обоих узлов. Лидер `pg-slave` вернул HTTP 200, а реплика `pg-master` — HTTP 503. Поэтому HAProxy направлял запросы только на `pg-slave`. Подключились через прокси, прочитали три строки и добавили ID 4 («Ластик»). Проверили напрямую на реплике, что там тоже появилась четвёртая строка.

![Проверка HAProxy и запись через прокси](screenshots/04-haproxy-log.jpg)

*Рисунок 3. Вывод curl и psql: HTTP 200 у лидера, HTTP 503 у реплики и запись ID 4 через HAProxy.*

![Страница статистики HAProxy](screenshots/04-haproxy-live.jpg)

*Рисунок 4. Страница статистики HAProxy после возврата реплики. Лидер pg-master отмечен UP, а для pg-slave проверка /primary возвращает HTTP 503.*

## 5. Автоматическое переключение лидера

Перед отключением оба узла содержали четыре одинаковые строки. Контейнер лидера остановили командой:

```bash
docker compose stop pg-slave
```

После остановки Patroni назначил `pg-master` новым лидером, а PostgreSQL перешёл на линию времени 2. HAProxy автоматически начал направлять подключения на новый лидер.

| Показатель | Результат |
| --- | --- |
| Время до HTTP 200 от нового лидера | 29 с |
| Время до подтверждённого чтения через HAProxy | 35 с |
| Число новых строк, добавленных через HAProxy | 3 |

Время считали с момента запроса на остановку. Когда новый лидер стал доступен через HAProxy, прочитали четыре старые строки и добавили ещё три с ID 5, 6 и 7. Затем открыли новое соединение и убедились, что все семь записей есть в базе. При этом старый лидер всё ещё был выключен.

![Автоматическое переключение лидера](screenshots/05-failover.jpg)

*Рисунок 5. Вывод команд остановки pg-slave, проверки нового лидера и вставки трёх строк через HAProxy.*

## 6. Автоматическая синхронизация вернувшегося узла

Контейнер `pg-slave` запустили с прежним томом `lab03-netadmin-proof_pg-slave`:

```bash
docker compose start pg-slave
```

Через 3 с после запроса на запуск реплика принимала поток WAL, содержала все семь строк и отставала на 0 байт. Среди семи строк были ID 5, 6 и 7, добавленные в отсутствие узла.

PostgreSQL получил историю линии времени 2 и применил недостающие WAL через физический слот `postgresql1`. Контейнер и том сохранились. Позиции LSN лидера и реплики совпали на `0/30326D0`.

![Возврат и автоматическая синхронизация](screenshots/06-rejoin.jpg)

*Рисунок 6. Вывод команд запуска и проверки реплики: тот же том, семь строк, линия времени 2 и отставание 0 байт.*

## 7. Вывод

В результате получили рабочий кластер PostgreSQL из двух узлов. При остановке лидера второй узел автоматически стал лидером, и мы продолжили читать и записывать данные через HAProxy. После запуска старого лидера он стал репликой и сам получил недостающие записи. К концу проверки Patroni снова показывал один лидер и одну реплику. Вариант 2 подтверждён.

## Воспроизведение работы

### Запуск

Нужны Docker с командой `docker compose`, оболочка Bash или Zsh и свободные локальные порты
`2181`, `5432`, `5433`, `5434`, `7001`. Выполняйте команды из этой папки.

Создайте локальный файл `.env` по шаблону [.env.example](.env.example). Для нового
кластера можно сгенерировать пароли командой:

```sh
test -e .env || (
    umask 077
    python3 -c 'import secrets; print("PATRONI_SUPERUSER_PASSWORD=" + secrets.token_urlsafe(24)); print("PATRONI_REPLICATION_PASSWORD=" + secrets.token_urlsafe(24))' > .env
)
```

Для существующих томов укажите пароли, с которыми был инициализирован кластер.
Оба узла получают одинаковые значения из Compose.

```sh
docker compose config --quiet
docker compose build pg-master
docker compose pull zoo haproxy
docker compose up -d --no-build --pull never zoo pg-master pg-slave
docker compose ps
docker compose exec -T pg-master patronictl -c /postgres0.yml list --extended
```

Для нового прогона используйте отдельное окружение с пустыми томами. Команды
создания таблицы ниже рассчитаны на один последовательный прогон.
В уже выполненной лабораторной достаточно команд просмотра.

Если при сборке APT сообщает `Release file ... is not valid yet`, проверьте
часы Docker и хоста. В исходном прогоне для расхождения с зеркалами
понадобился разовый допуск в четыре часа при сохранении проверки подписей.

```sh
docker compose build --build-arg APT_MAX_FUTURE_TIME=14400 pg-master
```

### Проверка репликации

Дождитесь пары `Leader` и `Replica / streaming` в выводе `patronictl`.
Имена контейнеров фиксированы, а роли определяет Patroni. Выполняйте следующие
блоки в одной оболочке, чтобы сохранить переменные и функции.

```sh
psql_node() {
    local node="$1"
    shift
    docker compose exec -T "$node" psql -X -U postgres -d postgres \
        -v ON_ERROR_STOP=1 "$@"
}

psql_proxy() {
    local node="$1"
    shift
    docker compose exec -T "$node" sh -c '
        export PGPASSWORD="$PATRONI_SUPERUSER_PASSWORD"
        exec psql -X -h haproxy -p 5432 -U postgres -d postgres -v ON_ERROR_STOP=1 "$@"
    ' sh "$@"
}

primary_code() {
    docker compose exec -T "$1" curl -sS -o /dev/null -w '%{http_code}' \
        "http://$2:8008/primary"
}

case "$(primary_code pg-master pg-master):$(primary_code pg-master pg-slave)" in
    200:503) leader=pg-master; replica=pg-slave; replica_config=/postgres1.yml ;;
    503:200) leader=pg-slave; replica=pg-master; replica_config=/postgres0.yml ;;
    *) printf 'Сначала дождитесь лидера и реплики.\n'; unset leader replica replica_config ;;
esac
printf 'Лидер: %s, реплика: %s\n' "$leader" "$replica"
```

Когда обе роли определены, создайте таблицу и проверьте строки на реплике.
Последняя команда должна завершиться ошибкой `25006` о режиме read-only.

```sh
psql_node "$leader" <<'SQL'
CREATE TABLE public.lab03_orders (
    id integer PRIMARY KEY,
    item text NOT NULL,
    quantity integer NOT NULL CHECK (quantity > 0)
);
INSERT INTO public.lab03_orders (id, item, quantity)
VALUES (1, 'Тетрадь', 3), (2, 'Карандаш', 5), (3, 'Линейка', 2);
SQL

psql_node "$replica" -c 'SELECT id, item, quantity FROM public.lab03_orders ORDER BY id;'
psql_node "$replica" -v VERBOSITY=verbose \
    -c "INSERT INTO public.lab03_orders VALUES (4, 'Ластик', 1);"
```

Если запрос на реплике выполнен сразу после записи, дождитесь применения WAL
и повторите чтение.

### HAProxy

```sh
docker compose up -d --no-deps --no-build --pull never haproxy
curl -fsS 'http://127.0.0.1:7001/;csv' | awk -F, '$1 == "postgres" {print $2, $18}'
psql_proxy "$replica" -c 'SELECT pg_is_in_recovery();' \
    -c 'SELECT id, item, quantity FROM public.lab03_orders ORDER BY id;' \
    -c "INSERT INTO public.lab03_orders VALUES (4, 'Ластик', 1);"
psql_node "$replica" -c 'SELECT * FROM public.lab03_orders WHERE id = 4;'
```

В статистике дождитесь единственного бэкенда `UP`. Через прокси запрос
`pg_is_in_recovery()` должен вернуть `f`. Для подключения с хоста используйте
`psql -h 127.0.0.1 -p 5432 -U postgres -d postgres -W` и значение
`PATRONI_SUPERUSER_PASSWORD` из локального `.env`. Страница статистики доступна по адресу
[127.0.0.1:7001](http://127.0.0.1:7001/).

### Автоматическое переключение и возврат узла

В уже работающем проекте этот сценарий приводит к временному перерыву
доступа через HAProxy. Перед остановкой убедитесь, что исходная реплика
видит все четыре записи.

```sh
psql_node "$replica" -c 'SELECT id, item, quantity FROM public.lab03_orders ORDER BY id;'
docker compose stop "$leader"
docker compose ps --all
docker compose exec -T "$replica" patronictl -c "$replica_config" list --extended
primary_code "$replica" "$replica"
curl -fsS 'http://127.0.0.1:7001/;csv' | awk -F, '$1 == "postgres" {print $2, $18}'
```

Повторяйте проверки статуса, пока оставшийся узел не станет лидером,
`/primary` не вернёт `200`, а HAProxy не отметит его как `UP`.
После этого запишите три строки через тот же адрес HAProxy,
пока прежний лидер остаётся отключённым.

```sh
psql_proxy "$replica" -c 'SELECT id, item, quantity FROM public.lab03_orders ORDER BY id;'
psql_proxy "$replica" -c "INSERT INTO public.lab03_orders
VALUES (5, 'Ручка', 4), (6, 'Блокнот', 2), (7, 'Маркер', 3) RETURNING *;"
psql_proxy "$replica" -c 'SELECT id, item, quantity FROM public.lab03_orders ORDER BY id;'
docker compose start "$leader"
docker compose exec -T "$replica" patronictl -c "$replica_config" list --extended
```

Дождитесь состояния `Replica / streaming` у вернувшегося узла и совпадения
данных. Переменная `leader` по-прежнему обозначает первоначального лидера,
а `replica` теперь обозначает новый лидер.

```sh
psql_node "$leader" -c 'SELECT pg_is_in_recovery();' \
    -c 'SELECT id, item, quantity FROM public.lab03_orders ORDER BY id;' \
    -c 'SELECT status, sender_host, slot_name, received_tli FROM pg_stat_wal_receiver;'
psql_node "$replica" -c 'SELECT application_name, state, sync_state,
    pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replay_lag_bytes
    FROM pg_stat_replication;'
docker compose logs --since 10m --timestamps pg-master pg-slave haproxy
```

На вернувшемся узле должны быть все семь строк, включая ID `5–7`.
Для возврата достаточно `docker compose start`, который использует прежний
контейнер и его том.
