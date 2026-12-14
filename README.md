# service-qiskit
![](https://img.shields.io/github/license/open-horizon-services/service-qiskit) ![Contributors](https://img.shields.io/github/contributors/open-horizon-services/service-qiskit.svg)

This is an Open Horizon service configuration intended to deploy a container running [Qiskit](https://www.qiskit.org/) with Jupyter, so quantum programs can be developed and run on an edge node and opened in a browser.

## Status

The service definition, Dockerfiles and Makefile for this service are not yet merged into this repository; they are proposed in [PR #3](https://github.com/open-horizon-services/service-qiskit/pull/3). Until that pull request is merged and fixed (see the audit comments on it), building and deploying the Qiskit container from this repository is not yet supported. This README will be expanded with build, run and publish instructions once those files land in `main`.

## Prerequisites

**Management Hub:** [Install the Open Horizon Management Hub](https://open-horizon.github.io/quick-start) or have access to an existing hub in order to publish a service and register your edge node.

**Edge Node:** You will need a Linux edge node with Docker installed and the Open Horizon agent (anax) installed and registered with a hub.

## Installation

Clone this repository to confirm it is checked out correctly:

``` shell
git clone https://github.com/open-horizon-services/service-qiskit.git
cd service-qiskit
```

There is nothing to build or publish from this repository yet; see the Status section above.

## Usage

To be completed when the service files from PR #3 land in `main`. The intended usage (from PR #3) is to build the container, run it locally with `make run`, and open the Jupyter interface in a browser, or to publish the service and pattern to a hub and deploy it to a registered edge node.

## Advanced details

### Authors

See [MAINTAINERS.md](MAINTAINERS.md).
