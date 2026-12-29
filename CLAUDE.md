# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

FARM stack (FastAPI, React, MongoDB) template that new repos are made from. Public. Nothing is deployed from it: `build_and_publish.yml` runs when a PR merges, but its AWS steps are commented out.

## Run and check

```
make install          # uv sync --locked, npm install in client/
make docker-up        # MongoDB and the backend on :8000
make dev              # backend with reload
make dev-frontend     # client on :5173
make lint             # ruff check and format check, as CI
make test             # pytest
npm --prefix client run lint
make build            # client -> client_build/
```

## Not visible in the code

- Copy `.env.example` to `.env` first. Environment variables win over `config/secrets.yml`; without that file, `config/secrets.example.yml` is read.
- A release changes the version in `pyproject.toml` and in `.version` together, then `uv lock` (CONTRIBUTING.md).

## Gotchas

- `/` serves the frontend only once `client_build/` exists (`make build`). In Compose the bind mount of the source tree hides the image's copy, so build on the host first.
- The Python image stages are Debian slim, not Alpine: pymongo publishes no musllinux wheel and the install runs with `--no-build`. A new dependency without a manylinux wheel fails the image build the same way. Keep `--no-build`.
- The runtime stage copies backend packages by name, so a new top-level package needs its own `COPY` line in the `Dockerfile`.

## Rules here

- Keep the code generic (`abc_*` placeholder naming) with no app-specific features. New features follow the route, service, model layering of the `abc_*` example.
