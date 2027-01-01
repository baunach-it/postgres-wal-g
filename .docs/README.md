---
type: index
title: postgres-wal-g
updated: 2027-01-01
---

# postgres-wal-g

Wissens-Layer zum Image `postgres-wal-g`, **dem DB-Image** mit WAL-G für Continuous Archiving und
Point-in-Time Recovery.

## Inhalt

- `project/research/how-it-works.md` — Postgres mit WAL-G-Binary, Einrichtung von `archive_command`, S3-Variablen
- `project/research/recommended-postgres-parameters.md` — empfohlene `-c`-Flags für den Container-Start

## Besonderheit: ist das DB-Image

Anders als die drei anderen Images ist `postgres-wal-g` **kein Tool-Container**, sondern das
PostgreSQL-Image selbst, das in `infrastructure-production` und `infrastructure-test` als
DB-Container läuft. Continuous Archiving ist ein Konfigurations-Layer **auf** PostgreSQL.

## Themen mehrerer Images

Sie liegen im Workspace:

- WAL-G Continuous Archiving: `../../../.docs/project/research/docker/postgres/wal-g-archiving.md`
- Restore auf einen Zeitpunkt: `../../../.docs/project/research/docker/postgres/pitr-restore-with-wal-g.md`
- `pg_dump` oder WAL-G: `../../../.docs/project/research/docker/postgres/pg-dump-vs-wal-g.md`
- Nur `linux/amd64`: `../../../.docs/project/decisions/docker/postgres/2026-05-04-amd64-only-all-images.md`
- Tags, Architekturen, CI: `../../../.docs/project/research/docker/postgres/image-conventions.md`
- Überblick zu diesem Image: `../../../.docs/project/research/docker/postgres/postgres-wal-g.md`

## Doku für Menschen

`../../../docs/src/content/docs/projekte/docker-images/Postgres-WAL-G/`
