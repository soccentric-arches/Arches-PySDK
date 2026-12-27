# Getting started with Arches-PySDK

## Prerequisites

- Python 3.10 or later and `uv`, or Docker for the `docker-*` targets.
- A sibling `Arches-HAL` checkout to regenerate bindings.

## Build

```sh
make setup
make build     # sdist and wheel, in Docker
```

## Run

Not applicable: this is a library. See `arches-sdk/examples/`.

## Test

```sh
make test
make lint
make typecheck
make docker-test   # without host Python or uv
```

## Troubleshooting

- No known issues recorded.
