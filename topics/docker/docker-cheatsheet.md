---
title: Docker — шпаргалка к сдаче
author: sane4ek1994
topic: docker
date: 2026-12-07
kind: notes
tags: [docker, dockerfile, compose, registry, trivy]
description: Краткий конспект к сдаче Docker с командами из практики «Доставка».
---

**Image** — слои ФС только для чтения + config. **Container** — процессы и writable layer, который исчезает при `docker rm`. `docker run` создаёт и запускает; `docker start` запускает существующий.

## 1. Сборка: context, слои, multi-stage

- `docker build -t dostavka-api:1.2 .` — точка задаёт **build context** (источник для `COPY`), а `-f` — путь к Dockerfile. В `.dockerignore`: `.env`, `.git`, тесты.
- **Слои и cache:** `COPY` зависимостей (`requirements.txt`, `vendor/`) → `RUN pip install --no-cache-dir …` → `COPY` кода. Правка кода не сбросит cache установки. Удаление файла в новом слое не освобождает место в старом.
- **Multi-stage:** Go в `FROM … AS builder`; в `alpine:3.21` — только бинарник через `COPY --from=builder`. Размеры `:fat` и `:1.0`: `docker image ls courier-tracker`; слои: `docker history IMAGE`. `USER` — запуск без root.

## 2. Переменные и секреты

- `ARG VERSION=dev` — ввод сборки (`--build-arg VERSION=1.4`); `ENV APP_VERSION=${VERSION}` — runtime default в образе. При запуске: `-e KEY=value` или `--env-file .env`.
- **BuildKit:** `docker build --secret id=pay_key,src=../secrets/pay_key .` из `~/dostavka/api`. `RUN --mount=type=secret,id=pay_key,required=true` монтирует `/run/secrets/pay_key` для распаковки модуля банка только на один шаг. Не писать ключ в слои или логи; не использовать `ARG`/`ENV`. Runtime-токен из `--env-file` виден через `inspect`.

## 3. Запуск и диагностика

- `docker run -d --name api -p 8080:8000 dostavka-api:1.2` → `curl -fsS localhost:8080/api/menu`. `-p ХОСТ:КОНТЕЙНЕР` публикует порт, `EXPOSE` — нет. Приложение слушает `0.0.0.0:8000`.
- **Упал?** `docker ps -a` → `docker logs --tail 50 api` → `docker inspect api` (exit code/config); `docker exec -it api sh` — только в запущенный. Логи пишем в stdout/stderr; для Python — `python -u`.
- **PID 1:** `docker stop` по умолчанию шлёт SIGTERM главному процессу, после таймаута — SIGKILL. Exec-form `CMD ["python","-u","notifier.py"]` или `exec python -u notifier.py` в `start.sh` убирает shell-посредника. `--init` пересылает сигналы и собирает зомби. `ENTRYPOINT` — исполняемая команда, `CMD` — defaults.
- **Healthcheck:** `HEALTHCHECK CMD curl -fsS http://localhost:8000/healthz || exit 1` (curl нужен в образе). `Up` ≠ `healthy`; `unhealthy` сам по себе не перезапускает контейнер.
- **Restart:** `on-failure` — ненулевой exit; `unless-stopped` — после падения/перезагрузки, но не после ручного stop. Для старого notifier: `docker update --restart=no notifier-v1`, затем `docker stop notifier-v1`.

## 4. Сети, данные, Compose

- Свой bridge: `docker network create appnet`, при запуске `--network appnet`. Контейнеры видят друг друга по имени/alias и внутреннему порту, без `-p`. `localhost` внутри — сам контейнер.
- `-v appdata:/data` — named volume, переживает замену контейнера; `-v "$PWD/config:/config:ro"` — bind mount с хоста. Compose: `docker compose up -d --build` → `docker compose logs -f` → `docker compose down` (без `-v` сохраняет named volumes).

## 5. Registry: выпуск 1.4

```bash
cd ~/dostavka/api
A=registry.dostavka:5000/dostavka-api
docker build --build-arg VERSION=1.4 -t "$A:1.4" .  # + --secret при сборке модуля
docker push "$A:1.4"
S=$(git rev-parse HEAD | cut -c1-7)
docker tag "$A:1.4" "$A:sha-$S" && docker push "$A:sha-$S"
```

`docker pull` обоих тегов → сравнить `Digest:`, записать `api-digest: sha256:…` в `~/dostavka/notes.txt`. Тег (даже `sha-*`) можно переназначить; digest — хеш манифеста/индекса, не Git SHA. Запуск: `docker run -d --name api -p 8080:8000 "$A@$DIGEST"`, где `DIGEST` — полный `sha256:…`.

## 6. Trivy: legacy-report

```bash
R=registry.dostavka:5000/legacy-report
trivy image --skip-db-update --scanners vuln --severity HIGH "$R:2023"
```

Сумма HIGH по всем targets → `legacy-high: N` в `~/dostavka/notes.txt`. Для `:2024.1` в `~/dostavka/legacy-report` сменить `FROM` на `alpine:3.20`, собрать `docker build --pull -t "$R:2024.1" .`. Сравнить выпуск и Alpine с `--severity HIGH,CRITICAL` на одной базе CVE. Если находок не больше и `docker run --rm "$R:2024.1"` запускает отчёт → `docker push "$R:2024.1"`. Тег `:2023` оставить для rollback. В CI: `--exit-code 1` делает находки ошибкой.
