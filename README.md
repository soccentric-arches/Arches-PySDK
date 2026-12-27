# Arches-PySDK

## Overview

Arches-PySDK provides `arches-sdk`, a typed Python gRPC client for the Arches HAL service. It runs on a laptop or other external machine.

## How it fits

![How Arches-PySDK fits in](docs/diagrams/system.drawio.svg)

Arches-PySDK connects to Arches-Client over gRPC. Its bindings are generated from the protobuf files in Arches-HAL.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
