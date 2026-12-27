# Getting started with Joshua-PySDK

## Prerequisites

- Python 3.10+ and `uv`, or Docker for the `docker-*` targets.
- Joshua-HAL checked out beside this repo to regenerate bindings.

## Build

```bash
make setup
make gen
make build     # sdist and wheel in Docker
```

## Run

This is a library. See the scripts in `joshua-sdk/examples/`.

## Test

```bash
make test
make check
make docker-test
```

## Troubleshooting

- Several scripts under `.claude/` and `tools/validate/` fail `bash -n`.
