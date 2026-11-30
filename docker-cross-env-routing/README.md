# Кейс: нарушение сетевой изоляции dev/staging/prod при rollback

После отката production с `v0.0.6` на `v0.0.5` Docker-контейнер
содержал нужную версию, но сайт продолжал отдавать `v0.0.6`.
Dev и staging попеременно возвращали обе версии. После изменения
сетевой конфигурации Docker Compose повторный rollback прошёл
успешно: **30 из 30 HTTP-ответов** соответствовали ожидаемым версиям.

## Проблема

Проект `drfoxg/blog` (Laravel + Docker Compose) работает в трёх
окружениях на одном VDS. Имена контейнеров, сети проектов и данные
разделены через `COMPOSE_PROJECT_NAME` и отдельные `.env`.
Подробнее об исходной архитектуре — в
[кейсе multi-env-docker-compose](../multi-env-docker-compose/README.md).

Dev и staging используют локальную сборку и bind mount кода,
prod — образы из GHCR с тегами `sha-<short SHA>`. Откат выполняется
ручным запуском workflow `Deploy` с параметром `image_tag`.

29.11.2026 при rollback на `sha-066a3fd` ожидалось:

| Окружение | Ожидаемая версия | HTTP-ответ до исправления |
| --------- | ---------------- | ------------------------- |
| dev       | v0.0.6           | v0.0.5 / v0.0.6           |
| staging   | v0.0.6           | v0.0.5 / v0.0.6           |
| prod      | v0.0.5           | v0.0.6                    |

При этом HTTP-запросы завершались успешно, а health check `/up`
не выявлял проблему.

**Бизнес-риск:** production-запрос может обрабатываться кодом
тестового окружения с его настройками и подключением к другой базе;
тестовый запрос — кодом production. Фактическое повреждение или
изменение чужих данных не установлено.

## Диагностика

### 1. Проверка журнала деплоев

```bash
$ tail -n 3 ~/blog/production-deploys.log
2026-11-29T06:33:38Z    sha-066a3fd     066a3fd066425edd7e4bdc178a266896a94be706
2026-11-29T07:03:31Z    sha-e0728a8     e0728a8c3dcd4eb6081f2dbd30b94a05bd22d2cd
2026-11-29T07:08:55Z    sha-066a3fd     066a3fd066425edd7e4bdc178a266896a94be706
```

Журнал показывает возврат к предыдущему тегу. Но запись в журнале
не подтверждает, что HTTP-запрос обслуживается нужным контейнером.

### 2. Проверка Docker-образов и запущенных контейнеров

Первоначальная гипотеза — rollback меняет тег `latest` или
перезапускает dev/staging вместо prod. Проверка `ci.yml`, `deploy.yml`
и Compose-файлов показала, что образы dev/staging независимы от
GHCR-образов prod, а workflow запускает job по выбранной ветке.

```bash
$ for tag in sha-c5daf7e sha-066a3fd sha-e0728a8; do
    echo "=== $tag ==="
    docker run --rm --entrypoint sh \
        "ghcr.io/drfoxg/blog:$tag" \
        -lc "grep -n 'release' /var/www/routes/web.php"
  done
=== sha-c5daf7e ===
10:        'release' => 'v0.0.4',
=== sha-066a3fd ===
10:        'release' => 'v0.0.5',
=== sha-e0728a8 ===
10:        'release' => 'v0.0.6',
```

```bash
$ for env in dev staging prod; do
    echo "=== $env ==="
    docker exec "blog-${env}-app-1" \
        grep -n 'release' /var/www/routes/web.php
  done
=== dev ===
10:        'release' => 'v0.0.6',
=== staging ===
10:        'release' => 'v0.0.6',
=== prod ===
10:        'release' => 'v0.0.5',
```

**Вывод:** для проверенных SHA сборка образов и выбор версии при
rollback корректны. Проблема проявляется при обработке HTTP-запроса.

### 3. Проверка Nginx и Docker DNS

Nginx Proxy Manager (NPM) направляет запросы на уникальные имена
контейнеров `blog-dev-blog-webserver-1`,
`blog-staging-blog-webserver-1`, `blog-prod-blog-webserver-1` (порт 80).

```bash
$ docker exec blog-prod-blog-webserver-1 getent hosts app
172.23.0.5        app  app

$ docker exec blog-prod-blog-webserver-1 \
    nginx -T 2>&1 | grep fastcgi_pass
        fastcgi_pass app:9000;
    #    fastcgi_pass   127.0.0.1:9000;
```

Сети и IP PHP-FPM проверены через `docker inspect`:

| Контейнер            | Сеть проекта | `nginxproxyman` | `sqldev-backend` |
| -------------------- | ------------ | --------------- | ---------------- |
| `blog-dev-app-1`     | 172.20.0.5   | 172.21.0.8      | 172.18.0.7       |
| `blog-staging-app-1` | 172.22.0.5   | 172.21.0.6      | 172.18.0.5       |
| `blog-prod-app-1`    | 172.23.0.5   | 172.21.0.4      | 172.18.0.3       |

`getent` вернул правильный IP prod, но эта проверка показывает
текущее разрешение DNS, а не адрес upstream, сохранённый Nginx
при загрузке конфигурации.

### 4. Запросы напрямую к внутренним Nginx (в обход NPM)

```bash
for env in dev staging prod; do
    echo "=== $env ==="
    IP=$(docker inspect \
        --format '{{(index .NetworkSettings.Networks "nginxproxyman").IPAddress}}' \
        "blog-${env}-blog-webserver-1")
    DOMAIN="blog-${env}.sulfurfun.ru"
    if [[ "$env" == "prod" ]]; then
        DOMAIN="blog.sulfurfun.ru"
    fi
    for i in {1..5}; do
        curl --noproxy '*' -fsS -H "Host: $DOMAIN" "http://$IP/"
        echo
    done
done
```

Фактические значения поля `release` (сокращённый вывод):

| Окружение / IP Nginx | 1     | 2     | 3     | 4     | 5     | Верных |
| -------------------- | ----- | ----- | ----- | ----- | ----- | ------ |
| dev / 172.21.0.7     | 0.0.6 | 0.0.5 | 0.0.6 | 0.0.5 | 0.0.6 | 3/5    |
| staging / 172.21.0.5 | 0.0.6 | 0.0.5 | 0.0.6 | 0.0.5 | 0.0.5 | 2/5    |
| prod / 172.21.0.3    | 0.0.6 | 0.0.6 | 0.0.6 | 0.0.6 | 0.0.6 | 0/5    |

**Вывод:** ошибка воспроизводится без NPM и публичного DNS.
Проблема локализована на участке внутренний Nginx → PHP-FPM
или при обработке запроса приложением.

## Причина (RCA)

Во всех трёх Compose-файлах сервис `app` (PHP-FPM) был подключён
к общей внешней сети `nginxproxyman`. Имя контейнера уникально,
но сетевой алиас сервиса `app` совпадал. Внутренние Nginx также
подключены к этой сети и используют `fastcgi_pass app:9000;`.

Кроме того, у `blog-webserver` отсутствовал `depends_on` от `app`.
При одном из запусков Nginx стартовал за 0.7 с, PHP-FPM — за 6.4 с.
Это создавало условия, при которых Nginx мог разрешить `app` в IP
соседнего окружения, пока собственный PHP-FPM ещё не был доступен.
При статическом `fastcgi_pass` разрешённые адреса могут сохраняться
до следующей загрузки конфигурации.

**Наиболее вероятная причина:** пересечение сетевых алиасов `app`
в общей Docker-сети в сочетании с порядком запуска и разрешением
upstream-адресов Nginx. Конкретный ошибочный IP upstream до
исправления не зафиксирован; механизм не доказан отдельно.

## Решение

Корректирующие изменения для `docker-compose.yml`,
`docker-compose.staging.yml` и `docker-compose.prod.yml`:

### 1. Изоляция PHP-FPM

Удалена лишняя связь сервиса `app` с сетью `nginxproxyman`.

Было:

```yaml
networks:
    - app-blog-network
    - nginxproxyman
    - sqldev-backend
```

Стало:

```yaml
networks:
    - app-blog-network
    - sqldev-backend
```

`blog-webserver` по-прежнему подключён к `app-blog-network` и
`nginxproxyman`, а `fastcgi_pass app:9000;` не меняется.
Теперь внутренний Nginx не разделяет сеть с PHP-FPM соседних
окружений. Общая сеть MySQL сохраняется; полной изоляции всех
сервисов на уровне хоста это не обеспечивает.

```text
NPM (nginxproxyman)
  ├─ dev Nginx     → blog-dev_app-blog-network     → dev app:9000
  ├─ staging Nginx → blog-staging_app-blog-network → staging app:9000
  └─ prod Nginx    → blog-prod_app-blog-network    → prod app:9000
```

### 2. Readiness PHP-FPM и порядок запуска Nginx

Вариант конфигурации, подготовленный для исправления:

```yaml
# app
healthcheck:
    test:
        - CMD
        - php
        - -r
        - 'exit(@fsockopen("127.0.0.1", 9000) ? 0 : 1);'
    interval: 5s
    timeout: 3s
    retries: 5
    start_period: 10s
```

```yaml
# blog-webserver
depends_on:
    app:
        condition: service_healthy
        restart: true
```

Healthcheck проверяет TCP-доступность порта 9000, а не исполнение
FastCGI-запроса или работу Laravel. `service_healthy` задаёт условие
запуска Nginx. `restart: true` относится к обновлениям зависимости
средствами Compose, а не к автоматическим рестартам Docker Engine.

### 3. Логирование upstream

Для диагностики следующих инцидентов существующий `log_format main`
предложено дополнить полями `host`, `nginx`, `ua`, `us`:

```nginx
log_format main '$remote_addr - $remote_user [$time_local] '
                '"$request" $status $body_bytes_sent '
                '"$http_referer" "$http_user_agent" "$http_x_forwarded_for" '
                'host=$host nginx=$hostname '
                'ua=$upstream_addr us=$upstream_status '
                'rt=$request_time uct=$upstream_connect_time '
                'uht=$upstream_header_time urt=$upstream_response_time';
```

`$upstream_addr` показывает фактический адрес backend, а
`$upstream_status` — статус его ответа. Финальные конфиги и логи
после исправления отдельно не приложены, поэтому наличие всех
дополнительных настроек не проверено.

## Результат

После изменения конфигурации выполнен повторный rollback prod
на `v0.0.6`, при этом dev и staging остались на `v0.0.7`.

```bash
for domain in \
    blog-dev.sulfurfun.ru \
    blog-staging.sulfurfun.ru \
    blog.sulfurfun.ru
do
    echo "=== $domain ==="
    for i in {1..10}; do
        curl -fsS "https://$domain/"
        echo
    done
done
```

| Окружение | Ожидаемая версия | Фактическая версия | Верных ответов |
| --------- | ---------------- | ------------------ | -------------- |
| dev       | v0.0.7           | v0.0.7             | **10/10**      |
| staging   | v0.0.7           | v0.0.7             | **10/10**      |
| prod      | v0.0.6           | v0.0.6             | **10/10**      |

До исправления — 5/15 правильных ответов при прямых запросах
к внутренним Nginx. После исправления — 30/30 правильных ответов
через публичные HTTPS-адреса. Это два контрольных сценария с
разными версиями и маршрутами, а не замеры одной нагрузки.

Наблюдаемая ошибка не повторилась. Rollback подтверждён на уровне
HTTP-ответов. **Статус: Resolved** (29.11.2026).

## Что бы я сделал иначе

- **Зафиксировать upstream до исправления.** Использовать `tcpdump`
  в сетевом namespace Nginx или заранее включить `$upstream_addr`
  в access log. Перезагрузка Nginx может изменить результаты DNS.
- **Проверять версию и окружение в CD.** `curl -fsS /up` проверяет
  доступность, но не гарантирует, что отвечает нужная версия.
  Добавить smoke-тест ожидаемого release/SHA и окружения перед
  записью успешного деплоя в журнал.
- **Не подключать PHP-FPM к сети reverse proxy без необходимости.**
  `COMPOSE_PROJECT_NAME` разделяет создаваемые Compose сети, но
  не изолирует контейнеры, подключённые к одной внешней сети.
- **Разделить проверку изменений**, если требуется доказать вклад
  каждого исправления в RCA. В данном кейсе это не делалось.

## Файлы кейса

- [TICKET-1 — неверная версия приложения после rollback](./tickets/TICKET-1.md)
