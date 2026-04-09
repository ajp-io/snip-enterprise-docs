# Helm Installation

Install Snip Enterprise into an existing Kubernetes cluster using Helm.

## Prerequisites

- Kubernetes 1.25+ with `kubectl` configured
- Helm 3.x installed
- Your license ID (shown in this portal — copy it from the top of the page or the License section)

## 1. Log in to the Replicated registry

```bash
helm registry login registry.replicated.com \
  --username <your-license-id> \
  --password <your-license-id>
```

## 2. Install Snip

```bash
helm install snip oci://registry.replicated.com/snip-enterprise/stable/snip \
  --version <chart-version> \
  --namespace snip --create-namespace \
  --set baseURL=https://<your-domain>
```

> **Chart version:** Find the current chart version in this portal under the Releases section, or ask your Snip administrator.

Replace `<your-domain>` with the domain or IP where Snip will be accessible.

To enable ingress (requires an ingress controller in your cluster):

```bash
helm install snip oci://registry.replicated.com/snip-enterprise/stable/snip \
  --version <chart-version> \
  --namespace snip --create-namespace \
  --set baseURL=https://<your-domain> \
  --set ingress.enabled=true \
  --set "ingress.hosts[0].host=<your-domain>" \
  --set "ingress.hosts[0].paths[0].path=/" \
  --set "ingress.hosts[0].paths[0].pathType=Prefix"
```

## 3. Verify

```bash
kubectl get pods -n snip
```

All pods should reach `Running` status within ~2 minutes. The `snip` pod, `snip-postgresql-0`, and `snip-redis-master-0` should all be Running.

## 4. Access

```bash
kubectl port-forward svc/snip 8080:80 -n snip
```

> **Note:** `kubectl port-forward` is for initial verification only. For production access, configure an ingress controller (pass `--set ingress.enabled=true` during install) or use `--set service.type=LoadBalancer`.

Then open `http://localhost:8080` in your browser.

## Upgrade

```bash
helm upgrade snip oci://registry.replicated.com/snip-enterprise/stable/snip \
  --version <new-chart-version> \
  --namespace snip \
  --reuse-values
```

> **New version:** Find the latest chart version in this portal under the Releases section.

Check the current installed version:

```bash
helm list -n snip
```

## Uninstall

```bash
helm uninstall snip -n snip
kubectl delete namespace snip
```
