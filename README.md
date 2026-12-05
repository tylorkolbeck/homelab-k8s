# homelab-k8s

GitOps repository for the homelab Kubernetes (k3s) cluster, managed by **ArgoCD ApplicationSets** and **Helm**.

## Repository Structure

```text
homelab-k8s/
├── values/
│   └── global.yaml                    # Cluster-wide variables (domain, tunnel ID, secrets, namespaces)
├── argocd/
│   ├── root-app.yaml                  # Root App-of-Apps watching `argocd/`
│   ├── infrastructure-appset.yaml     # ApplicationSet deploying `infrastructure/*`
│   └── workloads-appset.yaml          # ApplicationSet deploying `apps/*` via `charts/app-template`
├── charts/
│   └── app-template/                  # Reusable Helm chart for standard homelab applications
├── infrastructure/
│   ├── namespaces/                    # Managed namespaces (sync-wave -1)
│   ├── cloudflared/                   # Cloudflare Tunnel & ingress routing ConfigMap
│   ├── external-dns/                  # External-DNS controller (Cloudflare DNS automation)
│   └── reloader/                      # Stakater Reloader (auto-restarts pods on ConfigMap/Secret changes)
└── apps/
    ├── hello/                         # POC workload: hello.ghport.com
    │   └── values.yaml
    └── hello2/                        # POC workload: hello2.ghport.com
        └── values.yaml
```

## Centralized Variables

Cluster-wide settings are defined once in [`values/global.yaml`](values/global.yaml) and automatically injected into both infrastructure and workload charts by ArgoCD:

- **`global.domain`**: Base Cloudflare domain (`ghport.com`)
- **`global.appsNamespace`**: Default namespace for workloads (`apps`)
- **`global.cloudflare.tunnelId`**: Cloudflare Tunnel UUID
- **`global.cloudflare.credentialsSecret` / `apiTokenSecret`**: Secret names for Cloudflare credentials
- **`global.externalDns.txtOwnerId`**: External-DNS TXT ownership identifier (`k3s-gitops`)

## How to Add a New App

Adding a new application to the cluster only requires **2 steps**:

### 1. Create `apps/<app-name>/values.yaml`

Create a folder under `apps/` with your app name (for example, `apps/myapp/values.yaml`). The `workloads` ApplicationSet will automatically detect the new directory and deploy it using [`charts/app-template`](charts/app-template/values.yaml):

```yaml
replicaCount: 1

image:
  repository: nginxdemos/hello
  tag: plain-text

service:
  port: 80

dns:
  # Automatically creates <app-name>.<global.domain> CNAME in Cloudflare via External-DNS
  enabled: true
```

> See [`charts/app-template/values.yaml`](charts/app-template/values.yaml) for all supported options (`env`, `envFrom`, `persistence`, `resources`, `probes`, `reloader.auto`, etc.).

### 2. Add the Route to `infrastructure/cloudflared/values.yaml`

Append the subdomain to the `routes` list in [`infrastructure/cloudflared/values.yaml`](infrastructure/cloudflared/values.yaml):

```yaml
routes:
  - subdomain: argocd
    service: https://argocd-server.argocd.svc.cluster.local:443
    originRequest:
      noTLSVerify: true
  - subdomain: hello
  - subdomain: hello2
  - subdomain: myapp
```

> For any app in the `apps` namespace using port `80`, only `subdomain: <app-name>` is needed—the chart automatically resolves `http://<app-name>-svc.apps.svc.cluster.local:80` and Stakater Reloader restarts `cloudflared` automatically when the ConfigMap updates.

## Set Up a Linux Computer as the Server

This repository is designed for a single-node **k3s** cluster managed by **Argo CD**. The steps below assume a Debian/Ubuntu-like Linux distribution with `systemd`, a fresh cluster, and a working internet connection. If Argo CD or k3s is already installed, inspect the existing cluster before installing anything again.

### 1. Prepare the computer

- Give the computer a stable hostname and reserve its LAN IP address in your router's DHCP settings.
- Keep it powered, ventilated, and configured not to suspend while acting as a server. A laptop that sleeps will take the cluster offline.
- Install operating-system updates and keep a way to administer it locally or over SSH.
- Do not expose the Kubernetes API (port `6443`) directly to the public internet. Use a trusted LAN or VPN for administration.

### 2. Install k3s

On the computer that will host the cluster, install k3s using the official installer:

```bash
curl -sfL https://get.k3s.io | sudo sh -
```

Check that the service is running and the node is Ready:

```bash
sudo systemctl status k3s
sudo k3s kubectl get nodes
```

To use `kubectl` as your normal user, copy the cluster config and restrict access to it:

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown "$USER":"$(id -gn)" ~/.kube/config
chmod 600 ~/.kube/config
export KUBECONFIG="$HOME/.kube/config"
kubectl get nodes
```

This kubeconfig is for local administration on the server. Keep it private; it grants cluster-admin access.

### 3. Install Argo CD

Argo CD must be installed before this repository's root Application can be applied. The following resolves the latest stable release, uses that version in the manifest URL, and waits for the Argo CD deployments to become available:

```bash
ARGOCD_VERSION="$(curl -fsSL https://api.github.com/repos/argoproj/argo-cd/releases/latest | python3 -c 'import json,sys; print(json.load(sys.stdin)["tag_name"])')"
printf 'Installing Argo CD %s\n' "$ARGOCD_VERSION"
kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
kubectl apply --server-side --force-conflicts -n argocd -f "https://raw.githubusercontent.com/argoproj/argo-cd/${ARGOCD_VERSION}/manifests/install.yaml"
kubectl -n argocd wait --for=condition=Available deployment --all --timeout=5m
```

Do not expose the Argo CD admin interface publicly during setup. Use port-forwarding or a trusted private network until access is configured securely.

### 4. Add Cloudflare credentials to the cluster

These credentials are intentionally not stored in this Git repository. The `cloudflared` deployment expects a tunnel credentials JSON file in Secret `tunnel-credentials` in namespace `argocd`. Use the credentials file for the tunnel UUID in `values/global.yaml`:

```bash
kubectl create secret generic tunnel-credentials \
  --namespace argocd \
  --from-file=credentials.json=/secure/path/to/TUNNEL_ID.json
```

ExternalDNS expects a Cloudflare API token in key `token` of Secret `cloudflare-api-token` in namespace `kube-system`. The token needs permission to read the zone and edit DNS records for the configured domain. To avoid putting the token directly in shell history, first save it in a temporary file with restrictive permissions, create the Secret from that file, then remove the temporary file:

```bash
umask 077
read -rsp 'Cloudflare API token: ' CF_API_TOKEN; printf '\n'
printf '%s' "$CF_API_TOKEN" > /tmp/cloudflare-api-token
unset CF_API_TOKEN
kubectl create secret generic cloudflare-api-token \
  --namespace kube-system \
  --from-file=token=/tmp/cloudflare-api-token
rm /tmp/cloudflare-api-token
```

If you create a new Cloudflare Tunnel instead of reusing the configured one, update `global.cloudflare.tunnelId` in `values/global.yaml` to match it. Do not commit credentials or Secret manifests containing credential values.

### 5. Bootstrap this repository

From a clone of this repository, with `kubectl` connected to the new k3s cluster, apply the root Application:

```bash
kubectl apply -f argocd/root-app.yaml
```

Argo CD then watches the `argocd/` directory in the configured GitHub repository. Its ApplicationSets discover charts under `infrastructure/*` and workloads under `apps/*`; automated sync deploys changes after they are pushed to Git.

Check the initial deployment with:

```bash
kubectl get applications -n argocd
kubectl get pods -A
```

## Updating the Root Application

If the root Application needs to be re-created or updated manually, ensure `kubectl` is pointed at the intended cluster and run:

Ensure the `root-application` in ArgoCD points to the `argocd/` directory:

```bash
kubectl apply -f argocd/root-app.yaml
```
