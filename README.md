# Joshua-PySDK

## Overview

Python gRPC client library (`joshua-sdk`, imported as `joshua_sdk`) for running Joshua hardware tests from a laptop or external application. It requires Python 3.10 or later.

## How it fits

![How Joshua-PySDK fits in](docs/diagrams/system.drawio.svg)

It calls the `HalService` endpoint on Joshua-Client and generates its bindings from the `protos/` in Joshua-HAL.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
