# Yet Another Resource Manager — Projects

**Yet Another Resource Manager (YARM)** is a gRPC-based resource-management service
with pluggable infrastructure providers, a bidirectional agent/daemon channel,
protocol adapters (MCP + HTTP/REST), and pluggable storage. The former single-module
**`resource-manager`** monorepo was split into independent Go modules — one repository
per module — under the org
[`Yet-Another-Resource-Manager`](https://github.com/Yet-Another-Resource-Manager).

> This summary is maintained by hand and verified **2026-12-09**. Each module is its own
> private repo on branch `main`, and every `go.mod` pins **Go 1.26.10**. For the full
> agent-facing build guide and gotchas, see each module's own `AGENT.md`
> (e.g. [`common/AGENT.md`](https://github.com/Yet-Another-Resource-Manager/common/blob/main/AGENT.md)).

---

## The 12 modules

| # | Repo / module | What it is | Depends on (internal) |
|---|---------------|------------|-----------------------|
| 1 | [`common`](https://github.com/Yet-Another-Resource-Manager/common) | Shared library: `proto`, `resources`, `operations`, `mtls`, `adapters`, `daemon`, `databases` (interfaces + `sqlstore`/`sqlite`/`postgres`), and the user-facing `docs`. The foundation everything else builds on. | — |
| 2 | [`provider`](https://github.com/Yet-Another-Resource-Manager/provider) | The provider **interface + registry**. Note: module path is `…/provider` but the package is declared `providers`. | `common` |
| 3 | [`provider-docker`](https://github.com/Yet-Another-Resource-Manager/provider-docker) | Docker/Podman provider (containers, volumes, images, networks, services). | `provider`, `common` |
| 4 | [`provider-kubernetes`](https://github.com/Yet-Another-Resource-Manager/provider-kubernetes) | Kubernetes provider (pods, services, deployments, namespaces). | `provider`, `common` |
| 5 | [`provider-certificate`](https://github.com/Yet-Another-Resource-Manager/provider-certificate) | Certificate / CFSSL-CA provider (TLS certs, keys, CSRs). | `provider`, `common` |
| 6 | [`provider-cfssl`](https://github.com/Yet-Another-Resource-Manager/provider-cfssl) | CFSSL provider (**build-tag gated**: `//go:build cfssl`). | `provider`, `common` |
| 7 | [`provider-onepassword`](https://github.com/Yet-Another-Resource-Manager/provider-onepassword) | 1Password provider (vault metadata, secret items, variables). | `provider`, `common` |
| 8 | [`provider-linux`](https://github.com/Yet-Another-Resource-Manager/provider-linux) | Linux OS resource agent (was `providers/os/linux`). | `provider`, `common` |
| 9 | [`agent`](https://github.com/Yet-Another-Resource-Manager/agent) | The agent binary (`cmd/agent`) + `components/agent`. Links exactly one provider per build via build-tagged `with_*.go` files. Ships agent Dockerfiles, `build.sh`, `run.sh`. | `common`, `provider`, all `provider-*` |
| 10 | [`server`](https://github.com/Yet-Another-Resource-Manager/server) | The central gRPC server (`cmd/server`) + `components/server`, with `docker-compose.yml`, `.env.example`, and the Envoy load balancer (`server-lb/`). Backed by SQLite or PostgreSQL. | `common` |
| 11 | [`client`](https://github.com/Yet-Another-Resource-Manager/client) | API adapters (`cmd/api`, MCP + HTTP/REST) + `components/api` and the Vue.js web UI (`web/`). | `agent` (for `components/agent`), `common` |
| 12 | [`tests`](https://github.com/Yet-Another-Resource-Manager/tests) | Cross-module integration tests. | all of the above |

---

## Dependency graph

```
common
  └─ provider ─┬─ provider-docker
                ├─ provider-kubernetes
                ├─ provider-certificate
                ├─ provider-cfssl        (tag-gated: //go:build cfssl)
                ├─ provider-onepassword
                └─ provider-linux
agent ──> common, provider, provider-*   (via build-tagged imports in cmd/agent/with_*.go)
server ──> common
client ──> agent ──> common, provider      (+ web UI, no Go deps)
tests ───> common, provider, provider-*, agent, server, client
```

The `agent` links **one provider at a time** through per-provider build-tag files in
`agent/cmd/agent/with_*.go`. Each file is a one-line blank import guarded by
`//go:build <tag>`:

| Build tag | File | Links provider |
|-----------|------|----------------|
| `docker` | `with_docker.go` | `provider-docker/docker` (Docker + Podman) |
| `kubernetes` | `with_kubernetes.go` | `provider-kubernetes/kubernetes` |
| `certificate` | `with_certificate.go` | `provider-certificate/certificate` |
| `cfssl` | `with_cfssl.go` | `provider-cfssl/cfssl` |
| `onepassword` | `with_onepassword.go` | `provider-onepassword/onepassword` |
| `linux` | `with_linux.go` | `provider-linux/linux` |

A build with no matching tag links no provider and the registry returns
`providers.ErrProviderExcluded`.

---

## How it fits together

- **Server** — a gRPC service that stores resources and manages the agent lifecycle
  (register, renew, list, deregister). Backed by **SQLite (default)** or **PostgreSQL**.
  Exposes **18 resource types** across containers, Kubernetes, certificates, compute,
  and secrets.
- **Agents** — one per provider. Agents register with the server and communicate over
  unary gRPC calls or a long-lived **bidirectional streaming** channel (request/response
  correlation, heartbeats, auto-reconnect). The same `cmd/agent` binary is built with
  different build tags to produce `agent-container`, `agent-k8s`, `agent-cert`,
  `agent-cfssl`, and `agent-op`.
- **API / adapters** — the `client` module exposes the same operations as **MCP tools**
  and an **HTTP REST API** (e.g. `/api/v0`), and serves a **Vue.js web UI** (via Caddy).
  Adapters authenticate with their own UUID/token credentials, separately from agents.
- **Authentication** — agents authenticate with a UUID + token over gRPC metadata;
  failed attempts are rate-limited and the server returns its own token so clients can
  verify it.

### Resource types (18)

`generic` · `container` · `container_volume` · `container_image` · `container_network` ·
`container_service` · `k8s_pod` · `k8s_service` · `k8s_deployment` · `k8s_namespace` ·
`certificate` · `certificate_key` · `certificate_signing_request` · `compute_instance` ·
`secret_vault` · `secret_item` · `secret_variable`.

### Running the stack

`server/docker-compose.yml` brings up the PostgreSQL DB, the gRPC `server`, an Envoy
load balancer (`server-lb`), and the per-provider agent containers (plus Authentik for
auth and the Caddy web UI). Copy `server/.env.example` to `server/.env` first. Orchestration
helpers: `agent/build.sh` (compiles binaries) and `agent/run.sh` (docker-compose run).

---

## Build environment

There is **no Go toolchain on the build host** — build inside a container with podman
using the `golang:1.26` image and `GOTOOLCHAIN=local` (avoids a toolchain fetch). The
modules cross-reference each other by **relative `replace`** directives
(`…/<x> => ../<x>`), so a module only builds when its siblings are present next to it;
the root `go.work` (`use (…)` for every module) makes them resolve together.

```bash
# Build everything (workspace), canonical target linux/amd64
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 GOTOOLCHAIN=local \
  podman run --rm -v "$PWD":/work -w /work golang:1.26 bash -c 'go build ./...'

# Build a single agent variant, e.g. the Docker agent
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 GOTOOLCHAIN=local \
  podman run --rm -v "$PWD/..":/work -w /work/agent golang:1.26 \
  bash -c 'go build -tags docker -o /tmp/agent-container ./cmd/agent'
```

> **`provider-cfssl` is tag-gated** (`//go:build cfssl`): building it standalone needs
> `-tags cfssl`, otherwise `go build ./...` reports "matched no packages".

---

## Known gotchas (verified 2026-12-09)

- **`tests` does not currently compile.** ~45 call sites declare
  `srv, grpcAddr, cleanup := startTestServerOnPort(t)` but only use `grpcAddr`/`cleanup`,
  leaving `srv` "declared and not used". This predates the split. Fix by dropping the
  unused `srv` binding in the affected functions — **do not blanket-replace**, since many
  other sites *do* use `srv` (e.g. `srv.CreateByAgent`, `srv.Close`).
- **`provider-cfssl` is tag-gated** (`//go:build cfssl`); build it with `-tags cfssl`.
- **`daemon` portability.** `common/daemon/daemon.go` uses `syscall.Dup2`, which is
  undefined on linux/arm64 in this Go version. Builds on **linux/amd64 and darwin**, not
  linux/arm64.
- **`agent/build.sh` and CI assume the old single-module layout.** `build.sh` runs
  `go build ./cmd/server` and `go build ./cmd/api` from the agent dir, but those targets
  now live in the `server` and `client` modules. The `agent`/`client` CI workflows were
  carried over as-is and need their `go build ./cmd/…` paths / working-directories updated.
- **`provider-linux` has no agent Dockerfile.** `with_linux.go` and the `build.sh`
  `-tags linux` target exist, but `agent/.dockerfiles/` ships only `Dockerfile.agent`,
  `Dockerfile.agent-certificate`, `Dockerfile.agent-k8s`, and `Dockerfile.agent-op` —
  add a `Dockerfile.agent-linux` (or note the gap) before building a linux-agent image.
- **Untracked build artifacts.** The agent repo has a ~24 MB compiled `agent/agent`
  binary on disk that the `.gitignore` `./agent` entry does not catch. Do not commit it.
- **`server/server-lb` path nesting.** The Envoy config lives at
  `server/server-lb/server-lb/envoy.yaml`, but `docker-compose.yml` mounts
  `./server-lb/envoy.yaml`. Verify/align the path before starting the load balancer.
- **Do not run `go mod tidy` casually.** It re-resolves
  `github.com/docker/docker/api` to the newer `moby/moby/api` module and breaks the build.
  Each `go.mod` carries the full original external `require` set verbatim — keep the pins.
- **The original `resource-manager` repo still exists** in the org with the old monorepo.
  It was emptied locally only; nothing in the workspace references it.

---

## Publishing changes

Each module is its own git repo with `origin` →
`github.com/Yet-Another-Resource-Manager/<name>` (private). A change that touches, e.g.,
a provider interface in `provider` plus a caller in `agent` is **two commits on two
repos**, because the `replace` directives mean the build only succeeds with both siblings
present.
