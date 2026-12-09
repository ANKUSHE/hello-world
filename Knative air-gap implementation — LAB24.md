# Knative air-gap implementation — LAB24

Implementation started: 9 December 2026 (IST). Status: Phase 1, in progress.

## Scope and decisions

- Target workload cluster: `vkc24a`; exact kubeconfig context: `vkc24a:vkc24a` (corrected from the initial `vkc24` assumption).
- LAB24 is the air-gapped target; LAB11 is the internet-connected artifact preparation jumpbox. LAB26 is reference-only.
- Harbor24: `harbor24.lab24.sunfire.lab`; common Harbor25: `lab25-harbor.lab25.sunfire.lab`. Check existing images before downloading missing artifacts; plan replication of new Harbor24 images to Harbor25 and verify digests.
- Use latest compatible stable Knative release family, with exact component versions and digests pinned after official release/package inspection. v1.24.x is the candidate family, not yet installed.
- Proposed networking: Knative net-gateway-api with existing Istio Gateway API. Use dedicated Knative gateways; do not modify existing OpenTelemetry Demo gateway or route.
- Installation method: not finalized; compare offline release YAML and Operator approach. Prefer complete, inspectable offline artifact inventory and reproducibility; account for customer package requirements.

## Phase 1 — Verified LAB24 baseline (9 December 2026)

All checks were read-only. No installation or infrastructure changes reported.

| Check | Observed result |
|---|---|
| Target context | vkc24a:vkc24a (reported by user) |
| Kubernetes server | v1.37.1+vmware.4 |
| Nodes | 5 Ready: 3 control-plane, 2 workers |
| Node architecture | amd64 on all nodes |
| OS | Ubuntu 24.04.5 LTS |
| Runtime | containerd://2.4.0+vmware.2-fips |
| kubectl client | v1.30.10+vmware.1-fips; unsupported seven-minor skew against v1.37 |
| Istio | 5 CNI pods, 1 istio-support pod, 2 istiod pods all Running and Ready |
| istiod image | harbor.sunfire.lab/vsphere/supervisor/vks-standard-packages/3.8.0-20261021/vks-addons@sha256:85cc847217331c37c7620484bf4b693c142f880e8f976798ca52b8511fdd3c5b |
| Istio exact version | Not yet established by image reference |
| Gateway API | 10 CRDs listed; istio and istio-remote GatewayClasses Accepted=True |
| Existing gateway | otel-demo/otel-demo-gateway, class istio, address 10.24.90.108, Programmed=True |
| Existing HTTPRoute | otel-demo/otel-demo-http-route; otel-demo.vks.lab24.sunfire.lab |
| Knative | No matching namespaces, CRDs or Helm releases listed |
| Harbor24 and Harbor25 | HTTPS /v2/ returned 401; registry connectivity and jumpbox TLS worked; authentication/image availability and node pulls still to verify |
| Helm | v3.22.1 |
| imgpkg | 0.49.0 |
| Docker | 29.9.2 (CLI version only) |
| Disk | 153G available on root filesystem |

### Executed checks (as reported)

```bash
kubectl get nodes -o wide
kubectl version
kubectl get nodes -o custom-columns='NAME:.metadata.name,ARCH:.status.nodeInfo.architecture,OS:.status.nodeInfo.osImage,VERSION:.status.nodeInfo.kubeletVersion'
kubectl get pods -n istio-system -o wide
kubectl get deploy -n istio-system
kubectl get svc -n istio-system
kubectl get deploy istiod -n istio-system -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'
kubectl get crd | grep gateway.networking.k8s.io
kubectl get gatewayclass
kubectl get gateways.gateway.networking.k8s.io -A
kubectl get httproutes.gateway.networking.k8s.io -A
kubectl get ns | grep -i knative
kubectl get crd | grep -i knative
helm list -A | grep -i knative
curl -I https://harbor24.lab24.sunfire.lab/v2/
curl -I https://lab25-harbor.lab25.sunfire.lab/v2/
helm version
imgpkg version
docker --version
df -h
```

### Open items — not executed/verified yet

1. Locate or prepare an approved kubectl v1.37 client, preferably side by side without replacing the shared v1.30 binary. Kubernetes supports +/-1 minor client skew.
2. Establish exact Istio and Gateway API bundle versions; inspect GatewayClass capabilities and compare with selected net-gateway-api release requirements.
3. Verify LAB11 tools and access to GitHub and the release image registry; identify available disk.
4. Confirm customer package requirements, select installation method and pin release assets; inventory all static and dynamic runtime images, including queue proxy, migration and cleanup jobs.
5. Verify existing Harbor images, authentication and node access before deploying.

References: https://kubernetes.io/releases/version-skew-policy/ ; https://knative.dev/docs/install/ ; https://knative.dev/docs/install/yaml-install/serving/install-serving-with-yaml/ ; https://knative.dev/blog/articles/gateway-api-ingress-with-knative-operator/

## Revision 2 — 9 December 2026: Remaining prerequisite results

Reported LAB11 hostname: `lab11-jumpbox.lab11.sunfire.lab`. Helm v3.22.1, imgpkg 0.49.0, Docker CLI 29.9.2; root filesystem 115G available. GitHub HEAD HTTP 200, GCR `/v2/` HEAD 401, GHCR `/v2/` HEAD 405. HTTPS endpoints reachable; actual release asset and image access still to verify. LAB24 `pilot-discovery version` reports GitTag 1.31.0, Version 1.31-dev, revision c577d286682d4fbdbd5e79b67bff8c0728649563. Gateway API bundle annotation: v1.6.1. No compatible kubectl binary search result supplied yet.

Executed checks (reported):
```bash
# LAB11
hostname
helm version
imgpkg version
docker --version
df -h
curl -I https://github.com
curl -I https://gcr.io/v2/
curl -I https://ghcr.io/v2/
# LAB24
kubectl -n istio-system exec deploy/istiod -- pilot-discovery version
kubectl get crd gateways.gateway.networking.k8s.io -o jsonpath='{.metadata.annotations.gateway\.networking\.k8s\.io/bundle-version}{"\n"}'
```

### Phase 2 — Selected design (not deployed)

Use direct upstream release manifests for the lab implementation: Serving v1.24.2 (release 8 Dec 2026), net-gateway-api v1.24.1, Eventing v1.24.1 later. Rationale: transparent image references, fewer components, explicit digest mapping and independent patch versions. Operator remains an alternative for customer-mandated automated lifecycle management; official v1.24 Operator support table lists Serving/Eventing v1.24.0. This is a recommendation, not customer approval. Gateway API integration is beta; release test-env.sh pins Gateway API v1.4.1 and Istio 1.28.2, not the observed newer lab versions. Validate compatibility in lab; no production support claim and no existing gateway changes. If unsupported or GA-only required, reassess networking with customer. Use a separate approved kubectl v1.37 client; no shared binary replacement. Existing registry mirrors and node trust still to verify.

### Next planned actions (not executed)

On LAB11 prepare `/root/knative-airgap/v1.24/manifests/original`; download pinned `serving-crds.yaml`, `serving-core.yaml`, and `net-gateway-api.yaml` from official GitHub release assets. Compare SHA256 checksums against published release assets before inventory. Extract digest-pinned image references including ConfigMap queue-sidecar-image and review all dynamic image fields. Do not install optional HPA, default-domain, migration/cleanup or Eventing files until required and inventoried. No image layers downloaded or Kubernetes changes reported. Compatible kubectl search remains pending.

References:
- https://github.com/knative/serving/releases/tag/knative-v1.24.2
- https://github.com/knative/serving/releases/expanded_assets/knative-v1.24.2
- https://knative.dev/docs/install/operator/knative-with-operators/
- https://knative.dev/docs/admin/install/serving/install-serving-with-yaml/
- https://raw.githubusercontent.com/knative-extensions/net-gateway-api/knative-v1.24.1/hack/test-env.sh
- https://knative.dev/docs/install/yaml-install/eventing/install-eventing-with-yaml/
