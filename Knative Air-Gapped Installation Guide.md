# Knative Air-Gapped Installation Guide

## Purpose

Installs Knative **v1.24.0** on an air-gapped Kubernetes cluster using the Knative Operator, with all images served from the internal Harbor registry (`harbor26.lab26.sunfire.lab`).

Three components are installed, in this order:

1. Knative Operator (Helm, from the unpacked chart)
2. Knative Serving (`KnativeServing` custom resource)
3. Knative Eventing (`KnativeEventing` custom resource)

## Assumptions

- The cluster has no internet access and pulls images only from Harbor (`harbor26.lab26.sunfire.lab`).
- An internet-connected VM is available for downloading the Helm chart and images.
- Files can be copied from the internet-connected VM to the air-gapped VM with `scp`.
- Harbor has a `knative` project, and its certificate is trusted by the cluster nodes.
- `helm`, `kubectl`, and the tools used to copy images (`imgpkg` / `docker`) are available on the machines that need them.
- Istio and the Gateway API CRDs are already installed in the cluster (installed separately; out of scope for this guide).

## Prerequisites

- All images in Part 1 are available in Harbor **before** Part 2 begins.
- The `opentelemetry` namespace is labeled for privileged pod security:

```bash
kubectl label namespace opentelemetry pod-security.kubernetes.io/enforce=privileged --overwrite
```

---

## Part 1 - Required Images

Registry prefix used below: `harbor26.lab26.sunfire.lab/knative`
Upstream prefix (`GCR`): `gcr.io/knative-releases/knative.dev`

### 1.1 Operator images

| Component | Harbor reference | Upstream source |
|---|---|---|
| Operator | `.../operator/cmd/operator:v1.24.0` | not captured |
| Operator webhook | `.../operator/cmd/webhook:v1.24.0` | not captured |

### 1.2 Serving images

| Component | Harbor reference (as used in the `KnativeServing` CR) | Upstream source |
|---|---|---|
| activator | `.../serving/cmd/activator@sha256:986b7623548a759d9736e59512f1fceee7beb3cd5c39093b95d17d77f818308a` | `GCR/serving/cmd/activator@sha256:986b7623…308a` |
| autoscaler | `.../serving/cmd/autoscaler@sha256:0fcd0d222ea7a8c6628136cd516e7ff1f4cab5a736445abdfd6a9ebc004b8dff` | `GCR/serving/cmd/autoscaler@sha256:0fcd0d22…8dff` |
| autoscaler-hpa | `.../serving/cmd/autoscaler-hpa:v1.24.0` | `GCR/serving/cmd/autoscaler-hpa:v1.24.0` |
| controller | `.../serving/cmd/controller@sha256:9bf7db638f617e2d8086919cece028bb6b7598449039bc8eb4018cc599c324c4` | `GCR/serving/cmd/controller@sha256:9bf7db63…24c4` |
| webhook | `.../serving/cmd/webhook@sha256:7cc4b7bc704086497cf2b5733e20856f6e2d8c95822212d1e06f1fb8697c9a08` | `GCR/serving/cmd/webhook@sha256:7cc4b7bc…9a08` |
| queue-proxy | `.../serving/cmd/queue@sha256:acbd28666cc7eef7f9a3ed2495fb6d9e8fac1180b35a9f22246e3bb69c87a891` | `GCR/serving/cmd/queue@sha256:acbd2866…a891` |
| cleanup | `.../serving/cmd/cleanup@sha256:12a1fa0ec6548fb4e9bd2087c765bf371d68be00133238417f6811f9ae892f70` | `GCR/serving/pkg/cleanup/cmd/cleanup@sha256:12a1fa0e…2f70` |
| migrate | `.../serving/cmd/migrate@sha256:ce9a6e7171f1125949bd936e5891ca853ba9c2ea7e9fc83422a9a6b721722f93` | `GCR/pkg/apiextensions/storageversion/cmd/migrate@sha256:ce9a6e71…2f93` |
| net-gateway-api controller | `.../gateway-api/cmd/controller@sha256:40728ad710fe81ff138cdcaeffcc9c28a228d4e0520af24c9e87dc4d48fc0bcf` | `GCR/net-gateway-api/cmd/controller@sha256:40728ad7…0bcf` |
| net-gateway-api webhook | `.../gateway-api/cmd/webhook@sha256:cf352321973f212fe6a6b398cdae22d92579e9eb98172b0e5a4fe9d4e08dd7bb` | `GCR/net-gateway-api/cmd/webhook@sha256:cf352321…d7bb` |

### 1.3 Eventing images

| Component | Harbor reference (as used in the `KnativeEventing` CR) | Upstream source |
|---|---|---|
| controller | `.../eventing/cmd/controller@sha256:2a411f7ce81ebd483071e2b85af99e9ee62a8e8fee049c32a0a52c9ce2819ec4` | `GCR/eventing/cmd/controller@sha256:2a411f7c…9ec4` |
| webhook | `.../eventing/cmd/webhook@sha256:6537c9764d04372abdef88d576ee44bf718b83b55e5b07375710ea0e215633fe` | `GCR/eventing/cmd/webhook@sha256:6537c976…33fe` |
| channel_controller | `.../eventing/cmd/channel_controller@sha256:7939a26f4466246fc943790d451c878bb5d4fb57e19e86bb1a6bb734eba06aca` | `GCR/eventing/cmd/in_memory/channel_controller@sha256:7939a26f…6aca` |
| channel_dispatcher | `.../eventing/cmd/channel_dispatcher:v1.24.0` | `GCR/eventing/cmd/channel_dispatcher:v1.24.0` |
| jobsink | `.../eventing/cmd/jobsink@sha256:d3db25a74681dbc9b13f9e97648e4250a845b78215bcef406eb94d8ca40ebfa1` | `GCR/eventing/cmd/jobsink@sha256:d3db25a7…fa1` |
| mtchannel_broker | `.../eventing/cmd/mtchannel_broker@sha256:693cc6a6f9148953c4db58d82490fc994b52a3b23745ea028aac55ec993ed0bc` | `GCR/eventing/cmd/mtchannel_broker:v1.24.0` |
| filter | `.../eventing/cmd/filter:v1.24.0` | `GCR/eventing/cmd/filter:v1.24.0` |
| ingress | `.../eventing/cmd/ingress:v1.24.0` | `GCR/eventing/cmd/ingress:v1.24.0` |
| requestreply | `.../eventing/cmd/requestreply@sha256:e8ed257ac9531472ee59912477481dc811973aeecad5680a900f0062fdf6ce94` | `GCR/eventing/cmd/requestreply@sha256:e8ed257a…ce94` |
| mtping | `.../eventing/cmd/mtping@sha256:14aa2fec23011c08c3ed5a9e6db99b171f49a7744685a0a85ed9313dd168c045` | `GCR/eventing/cmd/mtping@sha256:14aa2fec…c045` |
| migrate | `.../eventing/cmd/migrate@sha256:4930e7d467df5b73ab8aebd24e6684189ec033e5e6415e78a994a35a3da4d927` | `GCR/pkg/apiextensions/storageversion/cmd/migrate@sha256:4930e7d4…d927` |

`...` = `harbor26.lab26.sunfire.lab/knative`. Digests are abbreviated (`…`) in the Upstream column only; use the full digest from the Harbor reference column.

### 1.4 Other images copied in the original installation (not referenced by the CRs above)

These were copied during the original install but are not referenced by the `KnativeServing` / `KnativeEventing` YAMLs. Confirm whether they are still required.

| Harbor repository | Upstream source |
|---|---|
| `.../eventing/cmd/channel_controller:v1.24.0` | `GCR/eventing/cmd/channel_controller:v1.24.0` |
| `.../eventing/cmd/in_memory/channel_dispatcher:v1.24.0` | `GCR/eventing/cmd/in_memory/channel_dispatcher@sha256:77bf26982b9437a1d4203745d2379bd9c2d61154e48bb2c0ae7a7b59242ed0ea` |
| `.../eventing/cmd/broker/filter` | `GCR/eventing/cmd/broker/filter@sha256:ce794edbe2c41f5da3fa50893732775988d920a5c6bf8a0c1b5115ea96ea1bc9` |
| `.../eventing/cmd/broker/ingress` | `GCR/eventing/cmd/broker/ingress@sha256:f6cfd10f79efda45270135f193b6828c556ada97a8582bd36ff4cd2f236ff074` |
| `.../pkg/apiextensions/storageversion/cmd/migrate` | `GCR/pkg/apiextensions/storageversion/cmd/migrate@sha256:4930e7d467df5b73ab8aebd24e6684189ec033e5e6415e78a994a35a3da4d927` |
| `.../eventing/cmd/mtping:v1.24.0` (repo `.../eventing/cmd`) | `GCR/eventing/cmd/mtping:v1.24.0` |

### 1.5 Optional images referenced in `eventing-core.yaml`

A scan of the downloaded Serving, Gateway API, and Eventing core manifests also shows the images below. They are **not** overridden in the `KnativeEventing` CR. They are not needed for the base install, but pods created for the related feature (for example an ApiServerSource, or the AWS/timer/log/JSONata integration sources and sinks) would try to pull them from the internet. Confirm whether any of these features are in use; if so, add them to Harbor and to the CR overrides.

- `GCR/eventing/cmd/apiserver_receive_adapter@sha256:0c553761a4b6553186bce7e39a5cdb225093e428393c5c4ee0ae724d83169941`
- `GCR/eventing/cmd/auth_proxy@sha256:4d771d0838a4cd759f0e4ef4c7182ddfe6fa752a9266b706255951a1602e964c`
- `gcr.io/knative-releases/aws-ddb-streams-source`, `aws-eventbridge-sink`, `aws-s3-sink`, `aws-s3-source`, `aws-sns-sink`, `aws-sqs-sink`, `aws-sqs-source`
- `gcr.io/knative-releases/jsonata-transformer`, `log-sink`, `timer-source`, `transform-jsonata`

### 1.6 Image transfer process

> Exact commands are intentionally omitted here and will be added later.

1. On the **internet-connected VM**, download every image listed in sections 1.1 to 1.3 (and 1.4 if confirmed as required).
2. Transfer the downloaded images from the internet-connected VM to the **air-gapped VM** with `scp`.
3. From the air-gapped VM, push the images to the internal **Harbor26** registry, using the repository paths in the "Harbor reference" columns.
4. Digest-referenced images must keep the same digest in Harbor, because the CRs pin them by `@sha256`.
5. In the original install, some images were also tagged `v1.24.0` on push (jobsink, mtping, requestreply, webhook, migrate), and some were copied with `--include-non-distributable-layers` (broker filter, broker ingress, requestreply, pkg migrate).

Verify that images are present in Harbor before continuing (browse the `knative` project in the Harbor UI, or inspect individual images):

```bash
docker manifest inspect harbor26.lab26.sunfire.lab/knative/eventing/cmd/channel_dispatcher:v1.24.0
```

---

## Part 2 - Install Knative Operator

### 2.1 Download the Helm chart (internet-connected VM)

```bash
helm repo add knative-operator https://knative.github.io/operator
helm repo update
helm search repo knative-operator --versions

helm pull knative-operator/knative-operator \
  --version <CHART_VERSION> \
  --untar
```

> **TODO:** record the chart version used (`<CHART_VERSION>`).

### 2.2 Transfer the chart to the air-gapped VM

```bash
scp -r knative-operator root@<AIRGAP_VM_IP>:/root/
```

On the air-gapped VM:

```bash
cd /root/knative-operator
ls
# Expected: Chart.yaml  templates  values.yaml
```

### 2.3 Point chart images to Harbor

Edit `values.yaml` and set the operator and webhook images to Harbor. Keep each `image` block in its existing position in the file (use `helm show values .` to see the structure):

```yaml
# operator
image:
  repository: harbor26.lab26.sunfire.lab/knative/operator/cmd/operator
  tag: v1.24.0

# webhook
image:
  repository: harbor26.lab26.sunfire.lab/knative/operator/cmd/webhook
  tag: v1.24.0
```

### 2.4 Install the chart

This installs the Knative management resources (operator and webhook).

```bash
helm install knative-operator /root/knative-operator \
  --create-namespace \
  --namespace knative-operator
```

> **TODO:** the original install command was not recorded. The command above follows the official Knative docs (release `knative-operator`, namespace `knative-operator`). Confirm the release name, namespace, and any extra flags that were actually used.

### 2.5 Verify

```bash
helm list -n knative-operator
kubectl get deployment knative-operator -n knative-operator
kubectl get pods -n knative-operator
```

The `knative-operator` deployment should show `READY 1/1`, and the operator and webhook pods should be `Running`.

---

## Part 3 - Install Knative Serving

### 3.1 Create the namespace

```bash
kubectl create namespace knative-serving
```

> **TODO:** confirm how the `knative-serving` namespace was created originally. The official docs include a `Namespace` resource alongside the CR. Skip this step if the namespace already exists.

### 3.2 Create the Gateways

Serving uses the Gateway API. Create two Gateways in `knative-serving` (`lab26-knative-gateways.yaml`):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: knative-ingress-gateway
  namespace: knative-serving
  annotations:
    networking.istio.io/service-type: LoadBalancer
spec:
  gatewayClassName: istio
  listeners:
    - name: http
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              kubernetes.io/metadata.name: knative-serving
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: knative-local-gateway
  namespace: knative-serving
  annotations:
    networking.istio.io/service-type: ClusterIP
spec:
  gatewayClassName: istio
  listeners:
    - name: http
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              kubernetes.io/metadata.name: knative-serving
```

```bash
kubectl apply -f lab26-knative-gateways.yaml
```

Verify:

```bash
kubectl get gateway -n knative-serving
kubectl get svc -n knative-serving
```

> The official docs create the Gateways **before** applying the Serving CR. Confirm this matches the original order.

### 3.3 Apply the Serving CR

Create `lab26-knative-serving-airgap.yaml`:

```yaml
apiVersion: operator.knative.dev/v1beta1
kind: KnativeServing
metadata:
  name: knative-serving
  namespace: knative-serving
spec:
  version: "1.24.0"
  registry:
    default: harbor26.lab26.sunfire.lab/knative/serving/cmd
    override:
      activator: harbor26.lab26.sunfire.lab/knative/serving/cmd/activator@sha256:986b7623548a759d9736e59512f1fceee7beb3cd5c39093b95d17d77f818308a
      autoscaler: harbor26.lab26.sunfire.lab/knative/serving/cmd/autoscaler@sha256:0fcd0d222ea7a8c6628136cd516e7ff1f4cab5a736445abdfd6a9ebc004b8dff
      autoscaler-hpa: harbor26.lab26.sunfire.lab/knative/serving/cmd/autoscaler-hpa:v1.24.0
      controller: harbor26.lab26.sunfire.lab/knative/serving/cmd/controller@sha256:9bf7db638f617e2d8086919cece028bb6b7598449039bc8eb4018cc599c324c4
      webhook: harbor26.lab26.sunfire.lab/knative/serving/cmd/webhook@sha256:7cc4b7bc704086497cf2b5733e20856f6e2d8c95822212d1e06f1fb8697c9a08
      queue-proxy: harbor26.lab26.sunfire.lab/knative/serving/cmd/queue@sha256:acbd28666cc7eef7f9a3ed2495fb6d9e8fac1180b35a9f22246e3bb69c87a891
      cleanup: harbor26.lab26.sunfire.lab/knative/serving/cmd/cleanup@sha256:12a1fa0ec6548fb4e9bd2087c765bf371d68be00133238417f6811f9ae892f70
      migrate: harbor26.lab26.sunfire.lab/knative/serving/cmd/migrate@sha256:ce9a6e7171f1125949bd936e5891ca853ba9c2ea7e9fc83422a9a6b721722f93
      net-gateway-api-controller/controller: harbor26.lab26.sunfire.lab/knative/gateway-api/cmd/controller@sha256:40728ad710fe81ff138cdcaeffcc9c28a228d4e0520af24c9e87dc4d48fc0bcf
      net-gateway-api-webhook/webhook: harbor26.lab26.sunfire.lab/knative/gateway-api/cmd/webhook@sha256:cf352321973f212fe6a6b398cdae22d92579e9eb98172b0e5a4fe9d4e08dd7bb
  ingress:
    gateway-api:
      enabled: true
  config:
    network:
      ingress-class: gateway-api.ingress.networking.knative.dev
    # Airgap correction: the registry override alone did not update
    # config-deployment, so the queue-proxy image is set explicitly.
    deployment:
      queue-sidecar-image: harbor26.lab26.sunfire.lab/knative/serving/cmd/queue@sha256:acbd28666cc7eef7f9a3ed2495fb6d9e8fac1180b35a9f22246e3bb69c87a891
```

```bash
kubectl apply -f lab26-knative-serving-airgap.yaml
```

Key points:

- `ingress.gateway-api.enabled: true` and the `gateway-api` ingress class select the Gateway API networking layer.
- `config.deployment.queue-sidecar-image` is required, because the registry override alone did not update `config-deployment`.

> **TODO (gateway mapping):** the official Knative docs say the Gateway API gateways must be mapped in the Serving CR under `spec.config.gateway` (`external-gateways` and `local-gateways`, each with `class`, `gateway`, `service`). The CR above has no `config.gateway` section, and the Gateways created in 3.2 are named `knative-ingress-gateway` and `knative-local-gateway` in `knative-serving`. Confirm how the mapping was set originally (for example by editing the `config-gateway` ConfigMap) and add it here. Do not copy the docs example values blindly: the `class`, `gateway`, and `service` names must match the Gateways and Services in this cluster.

### 3.4 Verify Serving

```bash
kubectl get deployment -n knative-serving
kubectl get knativeserving knative-serving -n knative-serving
kubectl get configmap config-deployment -n knative-serving -o yaml | grep queue-sidecar-image
```

All deployments should be `READY`, and the `KnativeServing` resource should show `READY True` and version `1.24.0`.

### 3.5 Configure the domain

> **TODO:** no domain configuration was recorded. Add the domain value and the method used. The official docs describe these options:
>
> - **Real DNS:** point a wildcard DNS record at the gateway address, then add `spec.config.domain` to the Serving CR (for example `"<your-domain>": ""`).
> - **No DNS (testing):** patch the `config-domain` ConfigMap, for example `kubectl patch configmap/config-domain -n knative-serving --type merge --patch '{"data":{"<your-domain>":""}}'`, and send requests with a `Host:` header.
>
> The docs' default `default-domain` job (sslip.io) is not covered by the image list in this guide, so it is not suitable here unless its image is added to Harbor.

To find the gateway address for DNS:

```bash
kubectl get gateway --all-namespaces
```

---

## Part 4 - Install Knative Eventing

### 4.1 Create the namespace

```bash
kubectl create namespace knative-eventing
```

> **TODO:** confirm how the `knative-eventing` namespace was created originally. Skip if it already exists.

### 4.2 Apply the Eventing CR

Create `knative-eventing.yaml`:

```yaml
apiVersion: operator.knative.dev/v1beta1
kind: KnativeEventing
metadata:
  name: knative-eventing
  namespace: knative-eventing
spec:
  version: "1.24.0"
  registry:
    default: harbor26.lab26.sunfire.lab/knative/eventing/cmd
    override:
      controller: harbor26.lab26.sunfire.lab/knative/eventing/cmd/controller@sha256:2a411f7ce81ebd483071e2b85af99e9ee62a8e8fee049c32a0a52c9ce2819ec4
      webhook: harbor26.lab26.sunfire.lab/knative/eventing/cmd/webhook@sha256:6537c9764d04372abdef88d576ee44bf718b83b55e5b07375710ea0e215633fe
      channel_controller: harbor26.lab26.sunfire.lab/knative/eventing/cmd/channel_controller@sha256:7939a26f4466246fc943790d451c878bb5d4fb57e19e86bb1a6bb734eba06aca
      channel_dispatcher: harbor26.lab26.sunfire.lab/knative/eventing/cmd/channel_dispatcher:v1.24.0
      jobsink: harbor26.lab26.sunfire.lab/knative/eventing/cmd/jobsink@sha256:d3db25a74681dbc9b13f9e97648e4250a845b78215bcef406eb94d8ca40ebfa1
      mtchannel_broker: harbor26.lab26.sunfire.lab/knative/eventing/cmd/mtchannel_broker@sha256:693cc6a6f9148953c4db58d82490fc994b52a3b23745ea028aac55ec993ed0bc
      filter: harbor26.lab26.sunfire.lab/knative/eventing/cmd/filter:v1.24.0
      ingress: harbor26.lab26.sunfire.lab/knative/eventing/cmd/ingress:v1.24.0
      requestreply: harbor26.lab26.sunfire.lab/knative/eventing/cmd/requestreply@sha256:e8ed257ac9531472ee59912477481dc811973aeecad5680a900f0062fdf6ce94
      mtping: harbor26.lab26.sunfire.lab/knative/eventing/cmd/mtping@sha256:14aa2fec23011c08c3ed5a9e6db99b171f49a7744685a0a85ed9313dd168c045
      migrate: harbor26.lab26.sunfire.lab/knative/eventing/cmd/migrate@sha256:4930e7d467df5b73ab8aebd24e6684189ec033e5e6415e78a994a35a3da4d927
```

```bash
kubectl apply -f knative-eventing.yaml
```

### 4.3 Verify Eventing

```bash
kubectl get deployment -n knative-eventing
kubectl get knativeeventing knative-eventing -n knative-eventing
```

All deployments should be `READY` (the official docs list `eventing-controller`, `eventing-webhook`, `imc-controller`, `imc-dispatcher`, `mt-broker-controller`, `mt-broker-filter`, `mt-broker-ingress`, `pingsource-mt-adapter`, and `sugar-controller`). `pingsource-mt-adapter` showing `0/0` is normal when no PingSource exists. The `KnativeEventing` resource should show `READY True` and version `1.24.0`.

---

## Part 5 - Final Verification

```bash
helm list -n knative-operator
kubectl get pods -n knative-operator
kubectl get knativeserving -n knative-serving
kubectl get knativeeventing -n knative-eventing
kubectl get pods -n knative-serving
kubectl get pods -n knative-eventing
kubectl get gateway -n knative-serving
kubectl get pods -A | grep -Ei 'ImagePullBackOff|ErrImagePull'
```

All pods should be `Running` or `Completed`, and the last command should return nothing.

> **TODO:** add a test Knative Service (image, URL, and expected response) once available, to prove end-to-end traffic through the Gateway.

## Validation Checklist

- [ ] `opentelemetry` namespace labeled `pod-security.kubernetes.io/enforce=privileged`
- [ ] All images in sections 1.1 to 1.3 are present in Harbor26 (digests match the CRs)
- [ ] Operator `values.yaml` points operator and webhook images to Harbor
- [ ] Operator Helm release installed; operator deployment `READY`
- [ ] `knative-ingress-gateway` and `knative-local-gateway` created in `knative-serving`
- [ ] `KnativeServing` applied; `READY True`; all `knative-serving` deployments `READY`
- [ ] `config-deployment` shows the Harbor `queue-sidecar-image`
- [ ] Gateway mapping (`config.gateway`) confirmed
- [ ] Domain configured
- [ ] `KnativeEventing` applied; `READY True`; all `knative-eventing` deployments `READY`
- [ ] No pods in `ImagePullBackOff` / `ErrImagePull`

## Troubleshooting

| Symptom | Action |
|---|---|
| `ImagePullBackOff` / `ErrImagePull` | The image is missing from Harbor, or the CR reference does not match it. Compare the repository path and tag/digest with Part 1. |
| Queue-proxy still pulls from the upstream registry | The registry override did not update `config-deployment`. Confirm `config.deployment.queue-sidecar-image` is set in the `KnativeServing` CR. |
| Digest mismatch / image not found | Digest-pinned images must keep the same digest when pushed to Harbor. Re-copy the image from the upstream source. |
| Pod rejected by pod security | Confirm the `opentelemetry` namespace label from Prerequisites is applied. |
| `KnativeServing` / `KnativeEventing` stays not ready | Check the operator logs: `kubectl logs -f deploy/knative-operator -n knative-operator`. |
| Knative Services get no address or route | Check the gateway mapping in the Serving CR (see the TODO in 3.3) and that both Gateways are `Programmed`: `kubectl get gateway -n knative-serving`. |

## Open Items

| # | Item | Section |
|---|---|---|
| 1 | Chart version (`<CHART_VERSION>`) and air-gapped VM IP | 2.1, 2.2 |
| 2 | Confirm the `helm install` release name, namespace, and flags | 2.4 |
| 3 | Confirm how the `knative-serving` and `knative-eventing` namespaces were created | 3.1, 4.1 |
| 4 | Confirm the order of the Gateways step relative to the Serving CR | 3.2 |
| 5 | Gateway mapping (`config.gateway` / `config-gateway`) | 3.3 |
| 6 | Domain configuration | 3.5 |
| 7 | Upstream sources for the Operator and operator-webhook images | 1.1 |
| 8 | Image transfer and push commands (to be added later) | 1.6 |
| 9 | Whether the images in 1.4 and 1.5 are needed | 1.4, 1.5 |
| 10 | Test Knative Service for end-to-end validation | Part 5 |

## References

- Knative Operator install: <https://knative.dev/docs/install/operator/knative-with-operators/>
- Configuring the Serving CR (Gateway API gateways): <https://knative.dev/docs/install/operator/configuring-serving-cr/>
