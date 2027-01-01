# Arches-PySDK

Python SDK for running Arches hardware tests over gRPC.

Arches-PySDK provides the package `arches-sdk`, imported as `arches_sdk`. It runs on a laptop, test bench or other machine and calls the `HalService` endpoint of Arches-Client on the device (NVIDIA Jetson Orin). Use it for test scripts that do not need Arches-Server.

## Features

- Connect to a device and list its peripherals
- Single tests, monitoring streams, event-triggered runs and long-running sessions
- Pause and resume of a running test
- Typed configuration and result classes for 51 hardware modules, generated from the Arches-HAL protobuf files
- Exceptions for connection, configuration, timeout and test errors; a failed test is a normal result, not an exception
- Type hints throughout, checked with `mypy --strict`

## Status

- Tested by the repository: the API against an in-process fake `HalService`. No board is needed.
- Not recorded: any test result against NVIDIA Jetson Orin hardware or a running Arches-Client.
- The first call that builds a module configuration raises `KeyError` unless that module's protobuf file is already imported. The example below imports it by hand.
- The scripts in `arches-sdk/examples/` default to port 50051, which is the Arches-Server port. Pass the client address with port 50052.
- `connect()` has no TLS or token option. Use the SDK on a trusted lab network.
- There is no command-line tool. The package is not recorded as published on PyPI; install it from this repository.

## Quick start

You need:

- Python 3.10 or later
- [uv](https://docs.astral.sh/uv/) and Make for development, or only pip to use the SDK
- A device that runs Arches-Client, reachable from your machine

```bash
git clone https://github.com/soccentric-arches/Arches-PySDK.git
cd Arches-PySDK
make setup                # development environment in .venv
```

To install the SDK in your own environment instead:

```bash
pip install ./arches-sdk
```

Then list the peripherals of a device:

```bash
.venv/bin/python arches-sdk/examples/01_connect_and_discover.py <board-ip>:50052
```

## Usage

Use the address of the board and the `HalService` port of Arches-Client, 50052 by default. This is not the Arches-Server port.

```python
import arches_sdk
import arches_sdk._proto.modules.imu_pb2  # needed once per module, see Status

with arches_sdk.connect("192.168.1.50:50052") as dev:
    print(dev.peripherals())
    result = dev.peripheral("imu").run_oneshot()
    for test in result.results:
        print(test.name, test.output.status.name)
        for key, value in test.output.metrics.items():
            print(" ", key, arches_sdk.metric_value(value))
```

| Call | Purpose |
|---|---|
| `connect(address, timeout=5.0)` | Open a connection and return a `Device`; the address must include the port |
| `dev.peripherals()`, `dev.module_info(id)` | List module ids, or read one entry |
| `dev.peripheral(id)` | Return a `Peripheral` |
| `run_oneshot()`, `self_test()` | Run once and return the result |
| `monitor(period_ms, duration_s)` | Yield results at an interval |
| `arm_event(...)` | Yield results when a condition is met |
| `start_long_running()`, `query_long_running()`, `stop_long_running()` | Control a background session |
| `pause()`, `resume()` | Pause or resume the running test |
| `metric_value(value)` | Convert a metric to a Python value |

The test calls are methods of `Peripheral`. A device runs one test at a time per connection. All SDK exceptions derive from `arches_sdk.IVVError`.

## Commands

| Command | Purpose |
|---|---|
| `make setup` | Create `.venv` with uv and install the SDK in editable mode with development tools |
| `make test` | Run pytest with coverage |
| `make lint`, `make typecheck` | Run ruff, or `mypy --strict` |
| `make check` | Run lint, type check and tests |
| `make build` | Build the sdist and wheel in Docker, into `arches-sdk/dist` |
| `make gen` | Regenerate the bindings from `../Arches-HAL/protos` |
| `make gen-check` | Fail if the committed bindings are out of date |
| `make docker-test`, `make docker-lint` | Run the tests or the linter in a container, without Python on the host |
| `make clean`, `make distclean` | Remove build output, or the virtual environment as well |
| `make help` | List all targets |

`make gen` and `make gen-check` need Arches-HAL checked out next to this repository.

## Testing

```bash
make check
```

The tests start a fake `HalService` on a local port and cover connection, discovery, each run mode and type conversion. They do not show that a module works on hardware.

## Repository layout

| Path | Contents |
|---|---|
| `arches-sdk/src/arches_sdk/` | The SDK; `_proto/` and `types/` are generated, do not edit them |
| `arches-sdk/examples/` | Seven scripts, from discovery to a small application |
| `arches-sdk/tests/` | Tests and the fake `HalService` |
| `arches-sdk/tools/` | Binding generators |
| `arches-sdk/pyproject.toml` | Package metadata and dependencies |
| `docs/` | Guides and the system diagram |
| `bootstrap.sh` | Runs the CI stages (`make ci`) |

## How it fits

![How Arches-PySDK fits in](docs/diagrams/system.drawio.svg)

Arches-PySDK connects to Arches-Client over gRPC. Its bindings are generated from the protobuf files in Arches-HAL.

## Documentation

- [Getting started](docs/getting-started.md)
- [Overview](docs/overview.md)
- [Package README](arches-sdk/README.md)
- [Examples](arches-sdk/examples/README.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
