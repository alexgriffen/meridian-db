# meridian-db

> Part of the [Meridian](https://github.com/alexgriffen/meridian) billing & revenue platform — split out as its own repository.

Postgres client, query builders, and migration runner. Enforces tenant-scoped access.

**Type:** package · **Owner:** @platform-api

## Depends on

Imports the following Meridian packages (cross-repo edges):

- [`@meridian/shared-types`](https://github.com/alexgriffen/meridian-shared-types)

## Depended on by

- [`meridian-api-gateway`](https://github.com/alexgriffen/meridian-api-gateway)
- [`meridian-billing-engine`](https://github.com/alexgriffen/meridian-billing-engine)
- [`meridian-webhook-dispatcher`](https://github.com/alexgriffen/meridian-webhook-dispatcher)

## Development

This repository is consumed as a git submodule of the [`meridian`](https://github.com/alexgriffen/meridian) umbrella repo,
which provides the pnpm workspace, Postgres, migrations, and docker-compose to run it end to end:

```bash
git clone --recurse-submodules https://github.com/alexgriffen/meridian
cd meridian && docker compose up --build
```
