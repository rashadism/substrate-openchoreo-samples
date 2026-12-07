# Agent Substrate on OpenChoreo: local setup and samples

A local k3d cluster with [Agent Substrate](https://ate.dev), OpenChoreo and its `agent-substrate-or` chart, plus a demo to run on it.

## Prerequisites

- Docker with 6 CPUs and 14 GB of memory, k3d 5.8+, kubectl 1.37+, Helm 3.14+
- curl, jq, openssl
- A checkout of [rashadism/openchoreo](https://github.com/rashadism/openchoreo) `main` at `../openchoreo`. Set `OPENCHOREO_DIR` if it is somewhere else.

## Install

```bash
local/install.sh --version latest-dev --with-build
```

Other options are passed on to OpenChoreo's `install/k3d/k3d-install.sh`.

Agent Substrate is installed from charts built off [agent-substrate/substrate#4149](https://github.com/agent-substrate/substrate/pull/4149). Set `SUBSTRATE_REGISTRY` to pull them from another registry.

## Run the demo

Build the sample agent and push it to the cluster's registry:

```bash
docker build -t localhost:10082/session-agent:dev samples/session-agent
```

```bash
docker push localhost:10082/session-agent:dev
```

Put the digest the push prints in place of `<digest>` in `samples/demo/components.yaml`, then apply the demo:

```bash
kubectl --context k3d-openchoreo apply -f samples/demo/
```

Wait until both agents are ready:

```bash
kubectl --context k3d-openchoreo get atetemplates -A
```

Find the `caller` pod and open a shell in it:

```bash
kubectl --context k3d-openchoreo get pods -A -l openchoreo.dev/component=caller
```

```bash
kubectl --context k3d-openchoreo exec -it -n <namespace> <pod> -- sh
```

Start a session, then call it with the id from the answer:

```bash
curl -X POST -H "Authorization: Bearer $(cat $ATE_TOKEN_FILE)" -d '{"requestId": "user-42"}' $AGENT_URL/_ate/v1alpha1/sessions
```

```bash
curl -H "X-Session-Id: <id>" $AGENT_URL/
```

The rest of the session API is in the chart's README, `install/helm/agent-substrate-or/README.md` in the OpenChoreo checkout.

## Samples

| Path | What it is |
|---|---|
| `samples/platform` | The project type, the agent component type and the session roles. `install.sh` applies them. |
| `samples/demo` | A project with two agents, a service and a component that calls an agent |
| `samples/session-agent` | The agent the demo runs |

## OpenChoreo with agent support

Agent support is not in an OpenChoreo release yet. The script installs `latest-dev` and then switches four components to images published from [rashadism/openchoreo](https://github.com/rashadism/openchoreo), using the charts in the checkout. To do the same on an OpenChoreo install of your own, run these from the checkout.

Helm does not update a chart's CRDs, so apply the four that carry the `ate` workload type:

```bash
for crd in components componenttypes clustercomponenttypes componentreleases; do kubectl apply --server-side --force-conflicts -f install/helm/openchoreo-control-plane/crds/openchoreo.dev_$crd.yaml; done
```

```bash
helm upgrade openchoreo-control-plane install/helm/openchoreo-control-plane \
  --namespace openchoreo-control-plane --reset-then-reuse-values \
  --set controllerManager.image.repository=ghcr.io/rashadism/openchoreo/controller \
  --set controllerManager.image.tag=8a7c9c8c6 \
  --set openchoreoApi.image.repository=ghcr.io/rashadism/openchoreo/openchoreo-api \
  --set openchoreoApi.image.tag=8a7c9c8c6 \
  --set clusterGateway.image.repository=ghcr.io/rashadism/openchoreo/cluster-gateway \
  --set clusterGateway.image.tag=8a7c9c8c6 \
  --set openchoreoApi.config.agentSubstrate.enabled=true
```

With Helm 4, add `--server-side=false` to that command. The upgrade also puts the chart's placeholder back in the `cluster-gateway-ca` ConfigMap. If your install filled it in by hand, as the k3d setup does, fill it in again and restart `controller-manager` and `openchoreo-api`.

```bash
helm upgrade openchoreo-data-plane install/helm/openchoreo-data-plane \
  --namespace openchoreo-data-plane --reset-then-reuse-values \
  --set clusterAgent.image.repository=ghcr.io/rashadism/openchoreo/cluster-agent \
  --set clusterAgent.image.tag=8a7c9c8c6 \
  --set clusterAgent.agentSubstrate.gatewayURL=http://ateor-gateway-admin.openchoreo-agent-substrate.svc.cluster.local
```

The agent chart takes its two images the same way, as `controller.image` and `gateway.image` with the names `ateor-controller` and `ateor-gateway`.

## Remove

```bash
k3d cluster delete openchoreo
```
