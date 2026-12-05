# Agent Guide

## Repository Model

This is a GitOps repository for a single-node k3s cluster. Argo CD watches the `main` branch of `https://github.com/tylorkolbeck/homelab-k8s.git`; pushed changes are the source of truth. Do not deploy app changes with ad hoc `kubectl apply` or Helm commands.

- `argocd/root-app.yaml` bootstraps the root Argo CD Application. k3s and Argo CD themselves are installed outside this repo; see `README.md` for bootstrap instructions.
- `argocd/workloads-appset.yaml` discovers `apps/*` and deploys each directory with `charts/app-template` into namespace `apps`.
- `argocd/infrastructure-appset.yaml` discovers `infrastructure/*` and deploys each chart.
- Shared domain, tunnel ID, zone ID, and secret names are in `values/global.yaml`.

Both ApplicationSets use Git directory generators. Their default refresh interval is 180 seconds, so a pushed change may take about three minutes to be discovered; deployment usually follows shortly after. For troubleshooting, force a refresh with:

```bash
kubectl --kubeconfig "$HOME/.kube/config" -n argocd annotate applicationset workloads \
  argocd.argoproj.io/application-set-refresh=true --overwrite
```

Use `infrastructure` instead of `workloads` to refresh the infrastructure ApplicationSet. This is a diagnostic/manual refresh, not normally required.

## Add An Internet-Facing App

For a standard HTTP app named `myapp`:

1. Add `apps/myapp/values.yaml`. Start from a neighboring app's values. Set the image and service port, and set `dns.enabled: true`.
2. Add `- subdomain: myapp` to `infrastructure/cloudflared/values.yaml`.
3. Commit and push both changes to `main`.

The directory basename becomes the Argo Application and Helm release name. With the default app-template values, the chart creates Service `myapp-svc` in namespace `apps` and annotates it with hostname `myapp.<global.domain>`. ExternalDNS reads that Service annotation and creates a proxied CNAME targeting `<global.cloudflare.tunnelId>.cfargotunnel.com` plus its ownership TXT record.

The Cloudflared route is separate and explicit. A route with only `subdomain: myapp` defaults to `myapp.<global.domain>` and `http://myapp-svc.apps.svc.cluster.local:80`. Set `service`, `serviceName`, `namespace`, or `port` when the app does not use those defaults. If a custom DNS hostname/subdomain is configured on the app, make the Cloudflared hostname match it.

Argo automatically syncs the generated Application. ExternalDNS creates the DNS record, and the Cloudflared ConfigMap update triggers the configured reloader. No manual Cloudflare DNS record or `kubectl` deployment is normally needed.

## Remove An App

Remove both `apps/<name>/` and the matching route from `infrastructure/cloudflared/values.yaml` in the same commit, then push. The workloads ApplicationSet removes the generated Application and its pruned resources. ExternalDNS currently runs with `policy=sync` and a TXT owner registry, so it removes records it owns for the deleted Service. Removing the tunnel route prevents a dangling ingress rule. DNS resolver caches can delay when deletion is visible externally. Review persistent data before deleting apps with PVCs.

Do not delete or overwrite unrelated Cloudflare records. ExternalDNS should only manage records associated with its Kubernetes Service annotations and ownership TXT records.

## Cloudflare And Secrets

- The ExternalDNS token is Kubernetes Secret `cloudflare-api-token`, key `token`, in `kube-system`. The token needs Zone `Zone Read` and Zone `DNS Edit` permissions scoped to `ghport.com`.
- `values/global.yaml` supplies the zone ID through `global.externalDns.zoneId`; the ExternalDNS Deployment passes it as `--zone-id-filter`.
- The token must not contain pasted CR/LF characters. When updating it, use `printf` and verify length/whitespace without printing the token.
- The tunnel credentials are in Secret `tunnel-credentials`, key `credentials.json`, in `argocd`.
- Never commit, print, or paste token values, tunnel credentials, kubeconfig contents, or Argo admin credentials. Secrets are provisioned in the cluster, not Git.

The Cloudflared Helm template's namespace line must remain quoted as `namespace: "{{ .Values.namespace }}"`. YAML formatters can corrupt unquoted Helm braces; check template diffs carefully.

## Verification

Use the user kubeconfig explicitly (or export `KUBECONFIG="$HOME/.kube/config"`); the local `kubectl` wrapper may otherwise try the root-owned `/etc/rancher/k3s/k3s.yaml`.

```bash
kubectl --kubeconfig "$HOME/.kube/config" -n argocd get applications
kubectl --kubeconfig "$HOME/.kube/config" -n apps get deployment,pod,service
kubectl --kubeconfig "$HOME/.kube/config" -n kube-system get deployment external-dns
curl -sS -L -o /dev/null -w '%{http_code}\n' https://<app>.<domain>
```

For a new app, confirm its Argo Application is `Synced/Healthy`, its pod is Ready, its Service has the expected ExternalDNS hostname and tunnel target annotations, and the public URL responds. If DNS is missing, inspect ExternalDNS logs and its zone-filter/token configuration. If DNS exists but the route fails, inspect the live `cloudflared-config` ConfigMap, Cloudflared logs, and rollout status.