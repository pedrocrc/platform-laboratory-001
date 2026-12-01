# platform-laboratory-001

Declarative local Kubernetes platform lab built on `kind`, combining **Cilium eBPF** (Gateway API ingress), **Argo CD**, **Backstage** Internal Developer Portal, **Kyverno**, **OpenTelemetry**, **cert-manager**, **MinIO**, and **Elastic Cloud on Kubernetes (ECK)**.

---

## Cluster Topology & Bootstrap

- **`kind.yaml`**: 3-node cluster (`1` control-plane + `2` workers) with `disableDefaultCNI: true`, local PVC host mounts (`/kind-pvcs`), and host port mappings (`3000`, `4433`, `5432`, `8080`).
- **`cluster-up.sh`**:
  1. Generates `kind-effective.yaml` from `PVCS_BASE_DIR` and creates the `kind` cluster.
  2. Installs Kubernetes **Gateway API `v1.1.0`** CRDs (standard + experimental `TLSRoute`).
  3. Deploys **Cilium `1.16.4`** via Helm with `l7Proxy=true` and `gatewayAPI.enabled=true` (`hostNetwork`).
  4. Installs **Argo CD**, enables the `backstage` read/service account, applies `argocd/manifests/` and `argocd/applications/`, and provisions the `argocd-secret` token for Backstage.

---

## Platform Components

Every core component includes a Backstage `catalog-info.yaml` descriptor and an Argo CD `Application` under `argocd/applications/`:

| Directory | Role |
| :--- | :--- |
| `argocd/` | GitOps control plane, application manifests, and `HTTPRoute` |
| `backstage/` | Backstage IDP app (`backstage/`) with PostgreSQL, MinIO, and Elasticsearch manifests |
| `cilium-http-gateway/` | Shared `Gateway`, `ClusterIssuer`, and TLS `Certificate` resources |
| `cert-manager/` | Automated TLS certificate issuance and lifecycle management |
| `kyverno/` | Policy-as-Code enforcement (`policy-add-labels.yaml` for Backstage/Kubernetes IDs) |
| `opentelemetry-operator/` | OpenTelemetry CRD and collector lifecycle management |
| `opentelemetry-collector/` | Telemetry ingestion pipeline (`otel-collector.yaml`) |
| `eck-operator/` | Elastic Cloud on Kubernetes operator |
| `minio-operator/` | S3-compatible object storage operator |
| `metrics-server/` | Core Kubernetes CPU/memory metrics API |
| `rancher/` | Local Path Provisioner storage config and `backstage-http-route.yaml` |

---

## Prerequisites & Usage

Requires `kind`, `kubectl`, `helm`, and `argocd` CLI:

```bash
export PVCS_BASE_DIR=/path/to/local/pvcs
mkdir -p "${PVCS_BASE_DIR}"
./cluster-up.sh
```
