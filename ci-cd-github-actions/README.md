# Кейс: CI/CD для dev/staging/prod: GitLab Flow с ветками окружений на GitHub Actions

После разделения окружений на одном VDS автоматизирован путь изменений
от pull request до production: CI, сборка образов в GHCR, продвижение
по веткам окружений, деплой с подтверждением и rollback по Git SHA.
При проверке rollback выявлена проблема сетевой изоляции; после её
исправления контрольный тест дал **30/30 корректных HTTP-ответов**.

## Проблема

Проект `drfoxg/blog` (Laravel + Docker Compose) уже имел отдельные
каталоги, `.env`, базы, Redis и маршруты NPM для dev/staging/prod.
Исходная инфраструктура описана в [кейсе изоляции окружений](../multi-env-docker-compose/README.md).
Но деплой каждого окружения требовал ручных действий на сервере:
`git pull`, сборка или загрузка образов, запуск контейнеров, миграции,
обновление кеша, перезапуск worker и HTTP-проверка.

1. **Человеческий фактор.** Можно выбрать не тот каталог или `.env`,
   пропустить `migrate`/`optimize`/`queue:restart`.
2. **Нет обязательных проверок перед merge.** Тесты, проверка стиля,
   валидация Compose и workflow выполнялись вручную или пропускались.
3. **Нет отдельного контроля выпуска в prod.** Требовалось разделить
   merge кода и разрешение на production-деплой.
4. **Нет воспроизводимого rollback.** Возврат к предыдущему коду
   не должен требовать пересборки образов или переписывания Git-истории.

**Бизнес-риск:** замедление релизов, случайный простой prod и
развёртывание непроверенной версии приложения.

## Роли

| Роль                     | Зона ответственности  | Что сделано в кейсе                                                                                  |
| ------------------------ | --------------------- | ---------------------------------------------------------------------------------------------------- |
| **CTO**                  | Технические решения   | Критерии приёмки TICKET-5: CI, продвижение по средам, approve prod                                   |
| **DevOps**               | CI/CD, инфраструктура | `ci.yml`, `deploy.yml`, GHCR, Ruleset, Environments, Makefile, rollback и журнал деплоев             |
| **Dev (Laravel)**        | Код приложения        | Использование `mysql_migrator`, `.env.example`, тесты, миграции, `/up` и поле `release` для проверки |
| **Аналитик (системный)** | Данные для тестов     | В учебной модели — требования к smoke-тестам staging без PII; отдельная реализация не подтверждена   |

## Решение

### 1. GitLab Flow с ветками окружений в GitHub

Используется вариант GitLab Flow с долгоживущими ветками окружений
(environment branches). GitLab Flow определяет модель работы с Git;
GitHub Actions — инструмент реализации CI/CD. GitLab как платформа
не используется.

```text
feature/*, fix/*
       │ PR + ci-gate
       ▼
      main ────────► DEV
       │ merge main → staging
       ▼
    staging ───────► STAGING
       │ merge staging → production
       ▼
   production ─────► approve → PROD
```

| Ветка        | Окружение                     | Как попадает код    | Как деплоится |
| ------------ | ----------------------------- | ------------------- | ------------- |
| `main`       | dev                           | PR из рабочей ветки | автоматически |
| `staging`    | staging                       | merge из `main`     | автоматически |
| `production` | production (`prod` в Compose) | merge из `staging`  | после approve |

`main` — основная ветка разработки; отдельная `develop` не нужна.
В `staging` и `production` не вносятся самостоятельные изменения
в рамках штатного процесса. Откат production не переносит назад
ветки `main` или `staging`.

### 2. `ci.yml` — Continuous Integration

CI запускается на `push` и `pull_request` для `main` и `staging`.

| Job              | Назначение                                                                                                       | Условие                            |
| ---------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| `detect`         | `dorny/paths-filter`: есть ли изменения вне документации                                                         | всегда                             |
| `lint-workflows` | `actionlint`, `make validate-makefile`                                                                           | `code=true`                        |
| `test`           | PHP 8.2, Composer, PHPUnit через `php artisan test`, `php-cs-fixer --dry-run --diff`, `docker compose config -q` | `code=true`                        |
| `build`          | matrix-сборка трёх образов и push в GHCR                                                                         | push, `code=true`, успешный `test` |
| `ci-gate`        | агрегатор `detect`, `lint-workflows`, `test`                                                                     | `always()`                         |

```text
                   ┌─ lint-workflows ───────┐
detect (code=true) ┤                        ├─ ci-gate
                   └─ test ─────────────────┘
                       └─ build (только push) → GHCR

detect (code=false) → ci-gate (тяжёлые job пропущены)
```

`predicate-quantifier: every` означает, что **один изменённый файл**
должен соответствовать всем правилам фильтра `code`, включая исключения
`**/*.md` и `docs/**`. Достаточно одного такого файла, чтобы `code=true`.
PR с PHP и README запускает CI, PR только с документацией — нет
(кроме `detect` и `ci-gate`).

Проверка Compose выполняется для трёх конфигураций с тестовыми
значениями переменных, без доступа к production-секретам. Она
проверяет конфигурацию, но не сетевую маршрутизацию работающих сервисов.

`ci-gate` — проверка для merge PR; он не агрегирует `build` и не
подтверждает наличие образов в GHCR. CI и CD — отдельные workflow,
реагирующие на push. Сам триггер push не заставляет CD ждать CI.

### 3. Сборка и публикация Docker-образов

| Образ GHCR                    | Dockerfile                |
| ----------------------------- | ------------------------- |
| `ghcr.io/drfoxg/blog`         | `Dockerfile.prod`         |
| `ghcr.io/drfoxg/blog-nginx`   | `Dockerfile.nginx`        |
| `ghcr.io/drfoxg/tgwsapiproxy` | `tgwsapiproxy/Dockerfile` |

На push в `main` или `staging` job `build` публикует для каждого
образа `sha-${GITHUB_SHA::7}` и `latest`. Для кеширования используется
Buildx (`cache-from`/`cache-to: type=gha` с отдельным scope на образ).

Dev и staging используют локальные образы (`blog-dev:latest`,
`blog-staging:latest`) и bind mount кода. Их локальные теги `latest`
не связаны с тегом `latest` в GHCR. Production использует образы
из GHCR с выбранным SHA, без bind mount исходного кода.

SHA-тег — версионный идентификатор по соглашению; тег в registry
технически можно перезаписать. Строгую неизменяемость обеспечивает
выбор digest (`@sha256:...`). Продвижение через staging в текущей
схеме не равно тестированию одного и того же бинарного артефакта:
staging собирается локально, а prod загружает отдельный GHCR-образ.

### 4. `deploy.yml` — Continuous Delivery / Deployment

Workflow срабатывает на push в `main`, `staging`, `production`, а
также запускается вручную через `workflow_dispatch` с `image_tag`.
Каждый job ограничен соответствующей веткой (`github.ref`).

| Шаг                | Dev / staging                           | Prod                                                                        |
| ------------------ | --------------------------------------- | --------------------------------------------------------------------------- |
| Код и конфигурация | `git pull --ff-only`                    | `git pull --ff-only`                                                        |
| Образы             | `down`, `build`, `up -d`                | GHCR login, проверка manifest, `pull`, `up -d`                              |
| Переменные         | `.env.compose.*` + локальный `.env`     | `.env` генерируется из Environment Secrets, `chmod 600`, экспорт переменных |
| Миграции           | `migrate --force`                       | `migrate --force --database=mysql_migrator`                                 |
| Кеш                | `optimize:clear` → `optimize`           | то же                                                                       |
| Очереди            | `queue:restart`                         | `queue:restart` с повторными попытками                                      |
| Проверка           | `curl -fsS /up` соответствующего домена | `curl -fsS /up`, затем запись в журнал                                      |

`runs-on: ubuntu-latest` — временный GitHub-hosted runner.
`appleboy/ssh-action` выполняет `script` уже на удалённом VDS,
поэтому Docker, `git pull`, миграции и лог деплоев относятся
к серверу, а не к runner.

Зависимости Redis и разделение MySQL runtime/migration пользователей
унаследованы из [кейса 5](../multi-env-docker-compose/README.md).
Для production важно, что approve задерживает выпуск, а не merge
в Git. Поэтому весь процесс — CI/CD с автоматическим dev/staging
и Continuous Delivery с ручным разрешением выпуска в prod.

### 5. Ruleset и GitHub Environments

`protect-main`:

- `Require a pull request before merging`;
- `Require status checks to pass` → `ci-gate`;
- `Block force pushes`, `Restrict deletions`.

Для `dev`, `staging`, `production` используются отдельные Environments.
Для staging и prod ограничены допустимые ветки; для production в
исходном описании настроены `Required reviewers` (`drfoxg`) и
выключен `Prevent self-review` (solo-проект).

Ruleset защищает Git-ветку, Environment — выполнение deployment job.
Approve не запрещает push в `production` и не доказывает, что код
пришёл из `staging`. Отдельную защиту ветки production следует
рассматривать независимо от Environment. Настройки GitHub описаны
по исходной версии кейса; снимки интерфейса не приложены.

Environment Secrets используются для SSH, `APP_KEY`, паролей БД и
Redis, Telegram и параметров прокси. `GHCR_TOKEN` нужен prod для
загрузки образов. В CI push в GHCR выполняется с `GITHUB_TOKEN` и
`packages: write`. Секреты не коммитятся; `.env.compose.*` содержит
только несекретные параметры Compose. Для `gh secret set` в исходной
реализации использован Fine-grained PAT; права ограничиваются задачей.

### 6. Автоматизация продвижения релизов через Makefile

Makefile объединяет штатные операции Git и GitHub CLI в команду
релиза, выполняемую из рабочего клона, а не из каталога production.

```bash
make release STALE_BRANCH=fix/environment-network-isolation
```

Последовательность по описанному процессу:

```text
git-pr → git-pr-checks → git-pr-merge
  → ожидание CI и dev deploy
  → git-sync-env (staging): merge origin/main
  → ожидание staging CI/deploy и сборки образов
  → git-sync-env (production): merge origin/staging
  → approve и ожидание production deploy
```

`make release` уменьшает число ручных команд, но не заменяет
обязательное подтверждение production. `git-sync-env` должен
сохранять правильное направление продвижения: `main → staging →
production`, а не `main → production` в обход staging.

### 7. Выбор production-версии и rollback

Обычный deploy вычисляет тег по коммиту-источнику. В проверенной
версии `deploy.yml` используется второй родитель merge-коммита,
если он есть, иначе текущий `HEAD`:

```bash
if git rev-parse --verify HEAD^2 >/dev/null 2>&1; then
    IMAGE_SOURCE_SHA=$(git rev-parse HEAD^2)
else
    IMAGE_SOURCE_SHA=$(git rev-parse HEAD)
fi
IMAGE_TAG="sha-$(git rev-parse --short=7 "$IMAGE_SOURCE_SHA")"
```

Это работает при принятом способе merge staging в production,
если для выбранного SHA уже опубликованы все образы. При squash,
rebase, другом направлении merge или docs-only push такой тег
может отсутствовать. Более надёжный вариант — явно передавать
проверенный SHA/digest из CI (см. рекомендации).

Ручной rollback: GitHub → Actions → Deploy → Run workflow,
ветка `production`, `image_tag=sha-<previous-good>`, approve.
`IMAGE_TAG` передаётся с runner в SSH-сессию (`envs: IMAGE_TAG`),
проверяется по формату и экспортируется перед Compose.
Перед развёртыванием `docker manifest inspect` проверяет наличие
GHCR-образов из `docker compose config --images` с выбранным тегом.

```bash
docker compose --env-file .env.compose.prod -f docker-compose.prod.yml pull
docker compose --env-file .env.compose.prod -f docker-compose.prod.yml up -d
```

Git-ветки при rollback не изменяются. Это откат **версии образов**, а
не всего состояния системы: `.env`, Compose-конфигурация и база данных
остаются текущими. Миграции должны быть совместимы с предыдущей версией;
rollback схемы и данных — отдельный план. Текущий workflow запускает
`migrate` и при ручном выборе тега.

После успешного `/up` на сервере добавляется TSV-запись в
`production-deploys.log`: UTC-время, тег и SHA исходного коммита
(при rollback ищется полный SHA по префиксу тега). Журнал хранится
вне рабочего Git-клона production. Смена тега не должна перезаписывать
историю. Скрипт выбора предыдущего отличающегося тега позволяет
пропускать повторные деплои одной версии. Запись означает прохождение
проверки workflow, а не доказательство корректной HTTP-маршрутизации.

Пример из журнала (29.11.2026):

```text
2026-11-29T06:33:38Z    sha-066a3fd    066a3fd066425edd7e4bdc178a266896a94be706
2026-11-29T07:03:31Z    sha-e0728a8    e0728a8c3dcd4eb6081f2dbd30b94a05bd22d2cd
2026-11-29T07:08:55Z    sha-066a3fd    066a3fd066425edd7e4bdc178a266896a94be706
```

### 8. Изоляция окружений и валидация rollback (кейс 6)

Первый rollback `v0.0.6 → v0.0.5` обнаружил дефект, который не видели
CI, `docker compose config -q` и `/up`: образы и код в контейнерах
были правильными, но HTTP-ответы принадлежали разным окружениям.

Подробная диагностика, команды и RCA — в
[кейсе 6: нарушение сетевой изоляции при rollback](../docker-cross-env-routing/README.md).
Наиболее вероятная причина — одинаковый сетевой алиас `app` в общей
сети `nginxproxyman` в сочетании с разрешением upstream Nginx и
порядком запуска. Ошибочный IP upstream до исправления не зафиксирован.

Корректирующая конфигурация:

- `app` подключён к собственной сети проекта и `sqldev-backend`,
  но не к `nginxproxyman`; `blog-webserver` остаётся в своей сети и
  сети NPM. Общая сеть MySQL сохраняется.
- Для PHP-FPM подготовлен TCP-healthcheck на порту 9000, для Nginx —
  `depends_on: app: condition: service_healthy` и `restart: true`.
  Worker не требует готовности FastCGI: он использует PHP CLI.
- В `log_format main` предложено добавить `host`, `$hostname`,
  `$upstream_addr`, `$upstream_status`.

```text
redis (healthy) → app (TCP readiness) → blog-webserver
        └───────────────→ worker (после app started)
tgwsapiproxy → независимый запуск
```

TCP-check не проверяет Laravel, `depends_on` не является постоянным
мониторингом, а `/up` не доказывает идентичность релиза. Финальные
Compose/Nginx-файлы после исправления отдельно не представлены;
результат подтверждён фактическим HTTP-тестом, а не аудитом файлов.

После изменений выполнен повторный rollback prod `v0.0.7 → v0.0.6`:

| Окружение | Ожидалось | Получено | Верных ответов |
| --------- | --------- | -------- | -------------- |
| dev       | v0.0.7    | v0.0.7   | 10/10          |
| staging   | v0.0.7    | v0.0.7   | 10/10          |
| prod      | v0.0.6    | v0.0.6   | 10/10          |

**30/30** HTTPS-ответов через публичные домены соответствовали
ожидаемому `release`. До исправления 5/15 прямых HTTP-ответов
внутренних Nginx были корректны (другие версии и маршрут запроса).
Это контрольные сценарии, а не измерение производительности.

## Что пошло не так (и как исправлено)

- **`deploy-prod` не выполнялся для нужной ветки** — в Environment
  `production` настроена разрешённая ветка `production`. Ограничение
  Environment и условие `if` job — разные механизмы.
- **`pull access denied for tgwsapiproxy`** — локальный тег и `build:`
  в prod заменены на GHCR-образ с `IMAGE_TAG`, без локальной сборки.
- **`WARN: REDIS_PASSWORD/TGWS_* not set`**, **Redis unhealthy**,
  **`source: not found`** — решения описаны в
  [кейсе 5](../multi-env-docker-compose/README.md): экспорт переменных
  или второй `--env-file`, `env_file`, healthcheck Redis, Bash в Makefile.
- **`Unable to locate a class or view for component [laravel-exceptions-renderer::navigation]`** — по исходному кейсу ошибка при `optimize` устранена очисткой кеша перед его пересозданием.
- **`paths-ignore` + Required checks = Pending** — при docs-only PR
  workflow не запускался. Заменено на `detect + ci-gate`.
- **После rollback HTTP возвращал чужую версию** — недостаточная
  сетевая изоляция; исправление и проверка вынесены в кейс 6.

## Результат

- CI на PR и push для `main`/`staging`, проверка `ci-gate` перед merge
  в `main`, lint workflow, тесты, стиль и валидация Compose.
- Сборка и публикация трёх образов в GHCR, разделение локальной
  сборки dev/staging и загрузки версионных образов prod.
- Продвижение изменений по GitLab Flow через `main → staging → production`,
  автоматизация операций Git/CI/CD через Makefile, approve production.
- Rollback на предыдущий SHA без изменения Git-истории; журнал деплоев.
- Контрольный rollback: 30/30 корректных HTTP-ответов после устранения
  наблюдаемого нарушения изоляции (кейс 6).

Замеры из первой версии кейса (исторические, не повторялись после
последних изменений):

| Операция                          | Время                      |
| --------------------------------- | -------------------------- |
| Ручной деплой                     | ~15 мин                    |
| docs-only CI (`detect → ci-gate`) | ~7 с                       |
| `test`                            | ~16 с                      |
| `build`                           | ~21–30 с на образ (matrix) |
| `deploy-dev`                      | ~30 с                      |

Время одного job не равно полному времени релиза с ожиданием CI,
продвижением по веткам и approve. Новых сравнительных замеров нет.

## Рекомендации

- **Release verification.** Перед записью успешного деплоя проверять
  ожидаемый SHA/release и окружение в HTTP-ответе, а не только `/up`.
  При rollback проверять также неизменность версий dev/staging.
- **Artifact promotion.** Передавать проверенный SHA/digest из CI,
  ждать успешную сборку всех образов для этого SHA и не выбирать тег
  только по структуре merge-коммита. Обрабатывать docs-only promotion,
  когда новый SHA не имеет образа. В перспективе тестировать тот же
  артефакт в staging, который отправляется в prod.
- **Production protection.** Не использовать неявный `latest`:
  `${IMAGE_TAG:?IMAGE_TAG must be set}` в GHCR-образах prod; при
  валидации Compose в CI передавать фиктивный SHA. Отдельно ограничить
  изменения веток staging/production и проверять направление merge.
  Если требовать `ci-gate` для PR в production, сначала включить
  соответствующий CI-триггер (сейчас его нет).
- **Deployment safety.** Сериализовать production deploy/rollback
  через `concurrency` без отмены уже выполняющегося выпуска; проверить
  привязку к конкретному SHA вместо произвольного `git pull` более
  нового коммита. При исчерпании попыток `queue:restart` завершать job
  ошибкой, а не продолжать запись об успехе. Эти гарантии не подтверждены
  в приложенном снимке workflow.
- **Secrets и данные.** Не коммитить `.env`, не выводить секреты в
  диагностику, не применять `migrate:fresh` при автоматическом деплое.
  Для staging — синтетические данные или обезличенный срез вне Git.
  Перед несовместимыми миграциями — backup и план восстановления.

## Next steps: ускорение и экономия CI

Оптимизации из первой версии рассматриваются как backlog, не как
реализованные результаты:

1. Измерить долю сборки PHP-расширений, Composer и pull слоёв;
   рассмотреть версионный PHP base image и кеш Composer по lockfile.
2. Параллелить независимые проверки и сборку только при сохранении
   запрета публикации/продвижения непроверенного артефакта.
3. Сохранять текущий пропуск build на PR; при более тонкой фильтрации
   учитывать изменения исходного кода, а не только Dockerfile.
4. Отменять устаревшие CI-запуски там, где это безопасно; для prod
   использовать отдельную политику concurrency. Добавить timeout.
5. Оценить registry cache, кеш pip-слоя и метрики времени этапов.
   Не отключать provenance лишь ради ускорения без оценки последствий.

## Файлы кейса

- [TICKET-5 — эпик: автоматизация CI/CD](./tickets/TICKET-5.md)
- [TICKET-6 — продвижение релизов по веткам окружений](./tickets/TICKET-6.md)
- [TICKET-7 — rollback и проверка версии приложения](./tickets/TICKET-7.md)

Связанные кейсы:

- [Кейс 5 — изоляция dev/staging/prod на одном хосте](../multi-env-docker-compose/README.md):
  [mysql_migrator](../multi-env-docker-compose/tickets/TICKET-2.md),
  [Redis и env_file](../multi-env-docker-compose/tickets/TICKET-3.md),
  [проверка переменных Laravel](../multi-env-docker-compose/tickets/TICKET-4.md).
- [Кейс 6 — нарушение сетевой изоляции при rollback](../docker-cross-env-routing/README.md):
  [TICKET-1 — инцидент](../docker-cross-env-routing/tickets/TICKET-1.md).

Документация: [GitLab Flow](https://about.gitlab.com/topics/version-control/what-is-gitlab-flow/),
[GitHub deployment environments](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments),
[dorny/paths-filter](https://github.com/dorny/paths-filter).
