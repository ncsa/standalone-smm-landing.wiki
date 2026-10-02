Kubernetes with Helm is the recommended way to run SMILE in production. Each component (the SMILE server, the GraphQL data server, every analysis algorithm, MinIO, RabbitMQ and Redis) runs as its own deployment, so you can scale components and configure storage independently, and Kubernetes' internal networking keeps the backing services off the public network.

The chart lives in [`ncsa/smm-deployment/charts/smile`](https://github.com/ncsa/smm-deployment/tree/develop/charts/smile). Its [README](https://github.com/ncsa/smm-deployment/blob/develop/charts/smile/README.md) lists every configurable value, and [`Deployment.md`](https://github.com/ncsa/standalone-smm-smile/blob/develop/Deployment.md) in the SMILE repository has additional background. This page walks through a complete install.

## Prerequisites

- A Kubernetes cluster (1.16+) with a persistent volume provisioner.
- An ingress controller. The chart can use Traefik v2 middleware (`ingress.traefik: true`).
- `kubectl` and Helm 3 on your machine.

## Install

The chart README's `helm repo add ncsa https://opensource.ncsa.illinois.edu/charts/` no longer works, because that chart repository has been retired. Install from a clone of the repository instead:

```bash
git clone https://github.com/ncsa/smm-deployment.git
cd smm-deployment/charts/smile

# fetch the MinIO, RabbitMQ and Redis sub-charts from Bitnami
helm repo add bitnami https://charts.bitnami.com/bitnami
helm dependency build

kubectl create namespace smile
```

> In 2025 Bitnami moved its charts to an OCI registry (`oci://registry-1.docker.io/bitnamicharts`), and the classic `charts.bitnami.com` index may no longer serve them. If `helm dependency build` can't find `rabbitmq`, `minio` or `redis`, point the `repository` entries in `Chart.yaml` at the OCI registry and run it again.

### Secrets

Credentials are kept out of `values.yaml` in a Kubernetes secret named `smile-server`, which the chart reads through `externalsecrets: "smile-server"`. Copy [`smile.secret.yaml.template`](https://github.com/ncsa/smm-deployment/blob/develop/charts/smile/smile.secret.yaml.template) to `secret.yaml`, fill it in, and create it:

```bash
kubectl -n smile create -f secret.yaml
```

The secret holds the CILogon, Clowder, Reddit, Box, Dropbox, Google and Twitter credentials, the Google Analytics key (`GA_KEY`), and the MinIO root user and password (`root-user`, `root-password`). See [Run SMILE with Docker Compose](Run-SMILE-with-Docker-Compose#2-configure-the-environment) for what each credential is and where to get it.

If your images come from a private registry, also create a pull secret:

```bash
kubectl -n smile create secret generic regcred \
  --from-file=.dockerconfigjson=regcred.json \
  --type=kubernetes.io/dockerconfigjson
```

### Values

Rather than editing `values.yaml` directly, put the settings you change in your own file, such as `values-smile.yaml`, which overrides the defaults. At a minimum, set the ingress hosts (`ingress.hosts[0].host` for SMILE, `ingress.hosts[1].host` for Clowder) and pin image tags instead of using `latest`. The image versions in [`docker/smile/config.txt`](https://github.com/ncsa/smm-deployment/blob/develop/docker/smile/config.txt) are a tested set.

### Deploy

```bash
helm upgrade --install smile . --namespace smile --values values-smile.yaml
```

Then open `https://<your SMILE host>` to check that it's working.

## Persistence

SMILE stores uploaded and generated data on a persistent volume (`smile_server.persistence.size`, 1 GB by default). To use an existing PersistentVolumeClaim, create the PV and PVC first and then install the chart. [`smile-pvc.yaml.template`](https://github.com/ncsa/smm-deployment/blob/develop/charts/smile/smile-pvc.yaml.template) is an example.

## Uninstall

```bash
helm uninstall smile --namespace smile
```
