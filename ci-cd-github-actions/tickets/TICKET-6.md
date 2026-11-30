# TICKET-6: Автоматизировать продвижение релизов по веткам окружений

**Открыл:** CTO  
**Исполнитель:** DevOps  
**Статус:** Done (базовый процесс)

## Контекст

Нужно исключить ручные операции в серверных каталогах и сохранить
направление GitLab Flow: `feature/fix → main → staging → production`.
GitHub Actions отвечает за CI/CD, GitHub Environments — за контроль
доступа к deployment job.

## Что сделано (DevOps)

- `detect + ci-gate` для code/docs-only PR, проверка `main` через Ruleset.
- CI: тесты, lint, Compose validation; matrix build и GHCR на code push.
- CD: отдельные job и окружения для каждой ветки, approve production.
- Makefile: создание PR, ожидание checks, merge и продвижение через
  `git-sync-env`, ожидание workflow в рамках `make release`.
- Prod использует SHA-образы; dev/staging — отдельные локальные сборки.

## Критерии приёмки

- [x] PR проходит обязательный `ci-gate` перед merge.
- [x] docs-only PR не зависает из-за пропущенного workflow (по исходному кейсу).
- [x] Настроена маршрутизация CD по веткам, включая approve prod.
- [x] Штатное направление merge: main → staging → production.

## Результат

При `make release STALE_BRANCH=fix/environment-network-isolation`
создан PR #36; проверки: 4 successful, 1 skipped. Операции продвижения
описаны в README. Отдельно не подтверждено, что финальный Makefile во
всех случаях ждёт build и deploy именно нужного SHA. `ci-gate` не
включает job `build`; CI и CD запускаются независимо на push.

## Связанные тикеты

- [TICKET-5 — эпик CI/CD](./TICKET-5.md)
- [TICKET-7 — rollback](./TICKET-7.md)
