# Metal³ Development Environment

This repository includes scripts to set up a Metal³ development environment.

## Build Status

[![Ubuntu dev env integration main build status](https://jenkins.nordix.org/buildStatus/icon?job=metal3-periodic-dev-env-integration-test-ubuntu-main&subject=Ubuntu%20dev%20env%20main)](https://jenkins.nordix.org/view/Metal3%20Periodic/job/metal3-periodic-dev-env-integration-test-ubuntu-main/)
[![CentOS dev env integration main build status](https://jenkins.nordix.org/buildStatus/icon?job=metal3-periodic-dev-env-integration-test-centos-main&subject=CentOS%20dev%20env%20main)](https://jenkins.nordix.org/view/Metal3%20Periodic/job/metal3-periodic-dev-env-integration-test-centos-main/)

## Instructions

Instructions can be found here: <https://book.metal3.io/developer_environment/tryit>

## Quickstart

Version v1beta1 is later referred as **v1betaX**.

The v1betaX deployment can be done with Ubuntu 22.04, 24.04 or
Centos 10 Stream target host images. By default, for Ubuntu based target hosts
we are using Ubuntu 24.04.

### Requirements

#### Dev env size

The requirements for the dev env machine are, when deploying **Ubuntu** target
hosts:

* 8GB of memory
* 4 cpus

And when deploying **Centos** target hosts:

* 16GB of memory
* 4 cpus

The Minikube machine is deployed with 4GB of RAM, and 2 vCPUs, and the target
hosts with 4 vCPUs and 4GB of RAM.

### Environment variables

```sh
export CAPM3_VERSION=v1beta1
export CAPI_VERSION=v1beta2
```

The following environment variables need to be set for **Centos**:

```sh
export IMAGE_OS=centos
```

And the following environment variables need to be set for **Ubuntu**:

```sh
export IMAGE_OS=ubuntu
```

And the following environment variables need to be set for **Flatcar**:

```sh
export IMAGE_OS=flatcar
```

By default the virtualization hypervisor used is kvm. To be able to use it
the nested virtualization needs to be enabled in the host. In case kvm or
nested virtualization are not available it is possible to switch to qemu,
although at this moment there are limitations in the execution and it is
considered as experimental configuration.
To switch to the qemu hypervisor apply the following setting:

```sh
export LIBVIRT_DOMAIN_TYPE=qemu
```

You can check a list of all the environment [variables](vars.md)

### Deploy the metal3 Dev env

Note: These scripts are invasive and will reconfigure part of the host OS
in addition to package installation, and hence it is recommended to run dev-env
in a VM. Please read the scripts to understand what they do before running them
on your machine.

```sh
./01_prepare_host.sh
./02_configure_host.sh
./03_launch_mgmt_cluster.sh
./04_verify.sh
```

or

```sh
make
```

### Deploy the target cluster

```sh
./tests/scripts/provision/cluster.sh
./tests/scripts/provision/controlplane.sh
./tests/scripts/provision/worker.sh
```

### Pivot to the target cluster

```sh
./tests/scripts/provision/pivot.sh
```

### Delete the target cluster

```sh
kubectl delete cluster "${CLUSTER_NAME:-"test1"}" -n metal3
```

### Ironic deployment options

Where Ironic runs depends on `BOOTSTRAP_CLUSTER` and `USE_IRSO`:

| `BOOTSTRAP_CLUSTER` | `USE_IRSO` | Where Ironic runs | How it is deployed |
|---|---|---|---|
| `kind` | `true` (default) | In the cluster | ironic-standalone-operator (IRSO) |
| `kind` | `false` | Containers on the host | `tools/run_local_ironic.sh` |
| `minikube` | `true` (default) | In the cluster | ironic-standalone-operator (IRSO) |
| `minikube` | `false` | In the cluster | `tools/deploy.sh -i` |
| `tilt` | ignored | Containers on the host | `tools/run_local_ironic.sh` |

IRSO is the default.

On kind, the in-cluster Ironic pod shares the kind node's network namespace.
dev-env connects the kind node to the host `provisioning` bridge with a veth
pair. The node-side end is named `ironicendpoint` so that keepalived can manage
the Ironic VIP (`CLUSTER_BARE_METAL_PROVISIONER_IP`). T

`IRONIC_TLS_SETUP` (default `"true"`) enables TLS for the Ironic API in all of
the options above.

### Deploying and developing with Tilt

Tilt can be used to run the CAPI, BMO, CAPM3, and IPAM components
for local development. For detailed instructions, see [Tiltfile.md](Tiltfile.md).

### Recreating local ironic containers

Running Ironic as local containers is a development-only workflow on kind and
tilt, enabled by setting `USE_IRSO="false"`. By default Ironic is deployed
in-cluster using the ironic-standalone-operator (IRSO).

The `run_local_ironic.sh` (and `deploy.sh`) scripts now ship with
metal3-dev-env in the `tools/` directory (they were previously part of the
baremetal-operator repository).

In case you want to recreate the local ironic containers enabled with TLS, you
need to use the following instructions:

```sh
source lib/common.sh
source lib/network.sh

export IRONIC_HOST="${CLUSTER_BARE_METAL_PROVISIONER_HOST}"
export IRONIC_HOST_IP="${CLUSTER_BARE_METAL_PROVISIONER_IP}"

source lib/ironic_tls_setup.sh
source lib/ironic_basic_auth.sh

./tools/run_local_ironic.sh
```

For more information regarding the TLS setup and running ironic locally please
refer to these documents:
[TLS](https://github.com/metal3-io/cluster-api-provider-metal3/blob/main/docs/getting-started.md)
, [Run local ironic](https://github.com/metal3-io/baremetal-operator/blob/main/docs/dev-setup.md).

### Test Matrix

The following table describes which branches are tested for different test triggers:

| test suffix  | CAPM3 branch | IPAM branch  | BMO branch/tag  |  Ironic-image tag | IPA branch    |
| ------------ | ------------ | ------------ | --------------- |  ---------------- | ------------- |
| main         | main         | main         | main            |  latest           | master        |
| release-1-15 | release-1.15 | release-1.15 | release-0.15    |  release-39.0     | stable/2026.1 |
| release-1-14 | release-1.14 | release-1.14 | release-0.14    |  release-37.0     | stable/2026.1 |
| release-1-13 | release-1.13 | release-1.13 | release-0.13    |  release-35.0     | stable/2026.1 |
| release-1-12 | release-1.12 | release-1.12 | release-0.12    |  release-33.0     | bugfix/11.3   |
| release-1-11 | release-1.11 | release-1.11 | release-0.11    |  release-31.0     | bugfix/11.1   |
