# Лабораторная работа № 2. Ansible + Caddy

**Дисциплина:** Администрирование компьютерных сетей

**Выполнили:**

- Малыхин Никита — К3341
- Суховаров Максим — К3340
- Сергеев Андрей
- Стахурский Константин — К3340

**Вариант:** 2а (локальное выполнение)

**Дата выполнения:** 21 декабря 2026 года

## Цель работы

В этой работе нужно разобраться с ad-hoc командами и плейбуками Ansible, а затем с их помощью установить и настроить веб-сервер Caddy. По выбранному варианту нужно добавить свою HTML-страницу и дополнительный HTTP-заголовок, проверить HTTPS и логи.

## 1. Установка и настройка Ansible

Выполняйте команды из этой папки в Ubuntu с запущенным systemd, например в WSL 2. Порт `127.0.0.1:443` должен быть свободен или принадлежать вашему экземпляру Caddy. Роль сохранит резервную копию существующего `/etc/caddy/Caddyfile` при его изменении.

Работу выполняли в Ubuntu 26.04.1 LTS через WSL 2 на Windows 11. Использовали systemd, Python 3.14.4 и Ansible Core 2.20.1. Ansible и Caddy находятся на одной машине, поэтому в [inventory](inventory/hosts) указали `localhost` и тип подключения `local`. Отдельный SSH-сервер не понадобился. Сначала установили нужные пакеты и проверили соединение:

```bash
sudo apt-get update
sudo apt-get install -y ansible curl openssl
ansible my_servers -m ping
```

![Ansible ping](screenshots/01_ansible_ping.webp)

*Рисунок 1. Конфигурация Ansible, локальный inventory и успешный ответ ping: pong.*

Проверили также работу ad-hoc команд с модулями shell и file: создали временный файл с текстом `test_file_content`, прочитали его, а затем удалили.

## 2. Плейбук управления файлами

Для первого задания написали плейбук [file_operations.yml](file_operations.yml). Он выполняет те же файловые операции, но теперь они запускаются одной командой. Сначала создаётся файл, проверяется его содержимое, затем текст меняется и проверяется ещё раз. В конце файл удаляется. Использовали модули `copy`, `command`, `debug`, `assert`, `file` и `stat`.

```bash
ansible-playbook --syntax-check file_operations.yml
ansible-playbook file_operations.yml
```

![Результат выполнения файлового плейбука](screenshots/02_file_playbook.png)

*Рисунок 2. Реальное выполнение файлового плейбука: создание, чтение, изменение и удаление файла.*

Плейбук отработал без ошибок: `ok=11, changed=3, unreachable=0, failed=0`. По выводу видно, что текст изменился с `test_file_content` на `updated_file_content`, а в конце файл действительно был удалён.

## 3. Установка Caddy и настройка роли

Дальше сделали плейбук [caddy_deploy.yml](caddy_deploy.yml) с ролью `caddy_deploy`. Для установки и настройки Caddy нужны права администратора, поэтому указали `become: true`. В роли описали установку Caddy 2.6.2, создание каталогов сайта и логов, копирование HTML и создание Caddyfile из шаблона. После изменения конфигурации handler перезагружает Caddy.

```bash
ansible-playbook --syntax-check caddy_deploy.yml
ansible-playbook caddy_deploy.yml --ask-become-pass
systemctl is-active caddy
cat /etc/caddy/Caddyfile
```

При запросе `BECOME password` введите пароль своей локальной учётной записи Ubuntu.

![Развёртывание Caddy](screenshots/03_caddy_deploy.webp)

*Рисунок 3. Результат выполнения роли, состояние службы Caddy и фактический Caddyfile.*

Получили `ok=10, changed=7, unreachable=0, failed=0`. Проверили, что Caddy запущен. Переменные вынесли в [vars/main.yml](roles/caddy_deploy/vars/main.yml), шаблон находится в [templates/Caddyfile.j2](roles/caddy_deploy/templates/Caddyfile.j2), а страница — в [files/index.html](roles/caddy_deploy/files/index.html). В отличие от примера в методичке, Caddy установили из репозитория Ubuntu.

## 4. Расширение Caddy и проверка HTTPS

Выполнили вариант 2а: сделали свою статическую страницу с надписью Hello world! и добавили заголовок `X-Lab: Ansible-Caddy`. Для Caddyfile использовали шаблон Jinja2. В него подставляются имя узла, путь к сайту и настройки логов.

```jinja2
{{ domain_name }} {
    bind 127.0.0.1
    tls internal
    root * {{ site_root }}
    file_server
    header {{ custom_header_name }} "{{ custom_header_value }}"

    log {
        output file {{ log.file }}
        format json
        level {{ log.level }}
    }
}
```

Так как сервер работает локально, настроили HTTPS для localhost с помощью внутреннего центра сертификации Caddy. На этапе проверки остановили вспомогательный сценарий и отправили запрос через curl вручную. Передали корневой сертификат Caddy, чтобы curl мог проверить сертификат сервера, не отключая проверку TLS.

```bash
sudo cat /var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt > caddy-root.crt
curl -v --noproxy '*' --resolve localhost:443:127.0.0.1 \
  --cacert caddy-root.crt -D headers.txt -o page.html \
  https://localhost/
grep -i '^x-lab:' headers.txt
grep -F 'Hello world!' page.html
```

![HTTPS и пользовательский заголовок](screenshots/04_https_headers.webp)

*Рисунок 4. Ответ HTTP/2 200, заголовок X-Lab: Ansible-Caddy и строка Hello world! в полученном HTML.*

В ответ получили 1071 байт HTML. Код ответа 200, есть заголовок `Server: Caddy` и наш `X-Lab`. Страница с нужным текстом загрузилась.

## 5. Сертификат и журналирование

Отдельно проверили сертификат с помощью OpenSSL: использовали `-CAfile`, `-verify_hostname` и `-verify_return_error`, чтобы проверить цепочку доверия и имя localhost. Затем посмотрели журнал Caddy в `/var/log/caddy/lab02-access.log`. В JSON-записи нашего запроса `GET /` по HTTPS видны статус 200 и добавленный заголовок.

```bash
openssl s_client -connect 127.0.0.1:443 -servername localhost -CAfile caddy-root.crt -verify_hostname localhost -verify_return_error </dev/null
sudo tail -n 5 /var/log/caddy/lab02-access.log
```

![Проверка сертификата и журнал доступа](screenshots/05_certificate_and_log.webp)

*Рисунок 5. Сертификат: Verify return code: 0 (ok); успешный запрос в JSON-журнале.*

## Вывод

В ходе работы разобрались с ad-hoc командами и научились выполнять несколько действий через один плейбук. С помощью Ansible установили Caddy и настроили свою страницу, HTTP-заголовок и логирование. Оба плейбука выполнились без ошибок. Для варианта 2а проверили HTTPS на localhost с внутренним сертификатом Caddy вместо публичного домена из примера. Сертификат прошёл проверку, страница открылась, запрос появился в логах.
