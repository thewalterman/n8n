# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

Infrastructure-as-code for running n8n and a local LLM inference service on a local Kubernetes cluster. This is **not** the n8n application source code — it's a Helm/K8s deployment configuration targeting a local homelab environment (`https://n8n.homelab.localhost:8443`).

## Commands

Tools are managed via [mise](https://mise.jdx.dev/) (versions defined in `mise.toml`): helm 3, helmfile, k3d, kubectl, mkcert.

First-time setup:

```bash
mise trust && mise install
```

Generate secrets (run once before first deploy):

```bash
mise run env-init   # writes REDIS_PASSWORD, N8N_ENCRYPTION_KEY and N8N_RUNNERS_AUTH_TOKEN to .env
```

Create cluster and deploy everything:

```bash
mise run k3d-create
```

The `k3d-create` task:

1. Runs `mkcert -install` to add the local CA to the system trust store
2. Creates a K3D cluster from `k3d.yaml`
3. Runs `helmfile sync` — hooks handle the rest:
   - `cert-manager` presync: creates namespace `cert-manager` and secret `ca-cert` from the mkcert CA
   - `cert-manager` postsync: applies `ClusterIssuer`
   - `envoy-gateway` postsync: applies `GatewayClass` and `Gateway`
   - `n8n-valkey` presync: creates namespace `n8n` and secrets `valkey-auth` and `n8n-core-secrets`
   - `n8n` postsync: applies `HTTPRoute`

`REDIS_PASSWORD`, `N8N_ENCRYPTION_KEY` and `N8N_RUNNERS_AUTH_TOKEN` are stored in `.env` (gitignored), loaded automatically by mise via `_.file = ".env"`.

To redeploy changes without recreating the cluster:

```bash
helmfile sync -l name=<release>   # single release (runs its hooks)
helmfile sync                      # all releases
```

## Architecture

### Cluster (`k3d.yaml`)

K3D with 1 server + 3 agent nodes. The server node has taint `CriticalAddonsOnly=true:NoExecute` — all workloads (n8n, Envoy Gateway, CNPG, Valkey) run on agent nodes automatically. Only k3s built-in components (CoreDNS, local-path-provisioner, klipper-lb) tolerate that taint. Storage volumes are mounted on agent nodes only. Host port 8443 is forwarded to port 443 via the k3d load balancer (HAProxy) — the editor is at `https://n8n.homelab.localhost:8443`.

The cluster runs on rootless Docker: `--kubelet-arg=feature-gates=KubeletInUserNamespace=true` is set on **both** server and agent nodes — without it on agents, kubelet fails to start (`permission denied` writing `/proc/sys/...`) and agents crash-loop.

### Helm Releases (in dependency order)

| Release | Namespace | Purpose |
|---------|-----------|---------|
| `cert-manager` | `cert-manager` | TLS with Gateway API support |
| `envoy-gateway` | `envoy-gateway-system` | Gateway API implementation (Envoy-based, chart version unpinned) |
| `cnpg` | `cnpg-system` | CloudNative PostgreSQL operator |
| `n8n-cnpg` | `n8n` | PostgreSQL cluster (`cluster.instances: 1`, 1Gi, pgvector extension) |
| `n8n-valkey` | `n8n` | Valkey queue backend (ACL auth, 512Mi persistent storage) |
| `n8n` | `n8n` | n8n application (official chart 2.x, OCI `ghcr.io/n8n-io/n8n-helm-chart/n8n`, chart version unpinned) |

Envoy Gateway bundles its own Gateway API CRDs — do not pre-install them separately (a newer CRD version would block the chart's CRD installation).

### n8n Configuration (`n8n.yaml`)

Uses the [official n8n Helm chart](https://github.com/n8n-io/n8n-hosting/tree/main/charts/n8n) (`oci://ghcr.io/n8n-io/n8n-helm-chart/n8n`), not the community-charts one. Structure differs significantly from the community chart: no `externalPostgresql`/`externalRedis`/`nodes.python`/`api.enabled` keys — see below.

- **Execution mode**: Queue (`queueMode.enabled: true`) — `n8n-worker` Deployment (3 replicas, matching the 3 agent nodes) processes jobs via Bull queue. `webhookProcessor.enabled: true` creates a separate `n8n-webhook-processor` Deployment (3 replicas) for incoming webhook/form/MCP traffic, with `disableProductionWebhooksOnMainProcess: true` so the main pod only serves the editor/API.
- **No DaemonSet**: the official chart only supports Deployments with a fixed `replicaCount` — there is no per-node pinning. Replica counts are set to 3 to approximate the previous one-pod-per-agent-node layout, not enforced by node count.
- **Queue backend**: Valkey (Redis-compatible) via `redis.host: n8n-valkey`, `redis.passwordSecret` pointing at Secret `valkey-auth` key `redis-password`
- **Database**: PostgreSQL via `database.host: n8n-cnpg-cluster-rw`, `database.passwordSecret` pointing at Secret `n8n-cnpg-cluster-app` key `password`
- **Task runners**: `taskRunners.enabled: true` — in queue mode the sidecar is added to worker pods only; main and webhook-processor run with `N8N_RUNNERS_MODE: external` (chart-managed)
- **Binary data**: Database mode — chart schema only has `s3`/`filesystem` storage modes, so `N8N_DEFAULT_BINARY_DATA_MODE: database` is set via `env.shared`. `filesystem` is incompatible with queue mode.
- **Monitoring**: no `ServiceMonitor` template in this chart at all (unlike the community chart's `serviceMonitor.enabled` toggle) — one would need to be applied manually via a helmfile hook if metrics collection is added later.

### Secrets

- **`ca-cert`** (namespace `cert-manager`): created by the `cert-manager` presync hook from the mkcert CA root. Used by cert-manager's `ca-issuer` ClusterIssuer to sign the wildcard TLS certificate.
- **`valkey-auth`** (namespace `n8n`): created by the `n8n-valkey` presync hook from `$REDIS_PASSWORD`. Key `redis-password` is used by both the Valkey chart (`aclUsers.default.passwordKey`) and the n8n chart (`redis.passwordSecret`).
- **`n8n-core-secrets`** (namespace `n8n`): created by the `n8n-valkey` presync hook. Referenced by `secretRefs.existingSecret` in `n8n.yaml` — the chart reads keys `N8N_ENCRYPTION_KEY` and `N8N_RUNNERS_AUTH_TOKEN` (the latter is required with task runners enabled — pods fail to start without it). `N8N_HOST`/`N8N_PORT`/`N8N_PROTOCOL` are no longer read by chart 2.x / n8n 3; public URLs come from `webhook.url`. Losing `N8N_ENCRYPTION_KEY` makes stored credentials unrecoverable.
- **`n8n-cnpg-cluster-app`**: auto-created by the CNPG operator, contains key `password` for the n8n DB user — consumed directly by `database.passwordSecret`, no chart workaround needed (unlike the community chart).

### TLS and Routing

mkcert CA → cert-manager `ca-issuer` ClusterIssuer → wildcard cert `*.homelab.localhost` stored in Secret `default/gateway-cert` → terminated at Envoy Gateway → HTTPRoute sends `n8n.homelab.localhost` to `n8n-main:5678` for everything except webhook/form/MCP paths, which go to `n8n-webhook-processor:5678` (mirrors the chart's own `ingress-webhook.yaml` path split, since Envoy Gateway uses Gateway API HTTPRoute instead of the chart's native Ingress).

All Gateway API resources (`GatewayClass`, `Gateway`, `ClusterIssuer`, `HTTPRoute`) are applied via helmfile postsync hooks in `helmfile.yaml` — there is no separate `config.yaml`.

The `GatewayClass` (name `envoy-gateway`, controller `gateway.envoyproxy.io/gatewayclass-controller`) is applied in the `envoy-gateway` postsync hook — the Envoy Gateway Helm chart does not create it automatically.

The `HTTPRoute` for n8n sets `timeouts.request: 0s` (standard Gateway API) to prevent Envoy from closing long-lived WebSocket connections used by the editor's live push at `/rest/push`.

### Task Runner Sidecar (JavaScript + Python)

The chart natively handles the `task-runner` sidecar when `taskRunners.enabled: true`. No post-renderer or custom launcher config is needed for Python — the `n8nio/runners` image runs both JavaScript and Python (`taskRunners.nativePythonRunner` was removed in chart 2.x).

- **Image**: `n8nio/runners:3.5.5-distroless` — set via `taskRunners.image.tag` (falls back to the main `image.tag` if left empty)
- The broker requires auth: the sidecar and the worker container both get `N8N_RUNNERS_AUTH_TOKEN` from Secret `n8n-core-secrets` (chart 2.x never generates it)

### Security Hardening

Applied in `n8n.yaml`, mostly via `env.shared` (a flat `NAME: value` map rendered into a ConfigMap loaded by every n8n process, not the task-runner sidecar):

| Measure | Setting |
|---------|---------|
| Public REST API disabled | `N8N_PUBLIC_API_DISABLED: true` |
| Community packages disabled | `N8N_COMMUNITY_PACKAGES_ENABLED: false` |
| SSRF protection | `N8N_SSRF_PROTECTION_ENABLED: true` — blocks requests to RFC 1918 / loopback from workflow nodes; `N8N_SSRF_ALLOWED_HOSTNAMES` for the internal LLM service is prepared but commented out |
| Secure cookie | `N8N_SECURE_COOKIE: true` — HTTPS-only, SameSite-strict |
| Encryption key | `secretRefs.existingSecret: n8n-core-secrets` — credentials encrypted at rest |
| Pinned image tags | `n8nio/n8n:3.5.5` and `n8nio/runners:3.5.5-distroless` |
| Telemetry disabled | `N8N_DIAGNOSTICS_ENABLED: false` + related vars — no data sent to n8n cloud |
| Task runner isolation | Distroless image, `allowPrivilegeEscalation: false`, all Linux capabilities dropped (chart-managed, not configurable) |
| Valkey ACL auth | Password from Secret, no plaintext credentials in values files |

### LLM Inference (`model.yaml`)

Defines a `Model` + `InferenceService` (LLMKube CRDs) for local LLM access from n8n workflows. The LLMKube operator and model are deployed together via a dedicated mise task (not part of `helmfile sync`):

```bash
mise run llmkube-deploy
```

The `llmkube-deploy` task: adds/updates the llmkube Helm repo, installs the operator with `--wait`, then applies `model.yaml`.

- **Model**: `gemma-e2b` — Gemma 4 E2B-IT Q8_0 GGUF from HuggingFace, served via llama.cpp runtime
- **InferenceService**: 1 replica, `ClusterIP` on port 8080, path `/v1/chat/completions` (OpenAI-compatible)
- The LLMKube operator downloads the model GGUF and manages pod lifecycle
- n8n workflows reach the model via internal DNS: `http://gemma-e2b-service.llmkube-system.svc.cluster.local:8080/v1`
- `N8N_SSRF_ALLOWED_HOSTNAMES: gemma-e2b-service.llmkube-system.svc.cluster.local` is present but **commented out** in `env.shared` in `n8n.yaml` — uncomment it to exempt the service from the RFC 1918 blocklist (hostname allowlist takes precedence over IP blocklist); until then, workflow calls to the model are blocked by SSRF protection

### Monitoring Readiness

The deployment does not include a monitoring stack, and the official n8n chart ships no `ServiceMonitor` template. Deploying `kube-prometheus-stack` into the `monitoring` namespace to activate metrics collection would also require adding a hand-written `ServiceMonitor` via a helmfile postsync hook, similar to the `HTTPRoute`.
