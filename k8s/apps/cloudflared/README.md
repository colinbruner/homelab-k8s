# Cloudflare Tunnel (cloudflared)

## Purpose

Routes public internet traffic into the cluster through a Cloudflare Tunnel, eliminating the
need for any open inbound ports on the home network. Public hostnames resolve to a tunnel
CNAME; `cloudflared` connects outbound to Cloudflare and forwards each hostname to the origin
set for it in Terraform.

The tunnel is **remotely managed**: its routes, DNS records and Access apps live in
[homelab-automation](https://github.com/colinbruner/homelab-automation) under
`terraform/clouds/cloudflare/zero-trust/`. This directory only runs the connector.

## Dependencies

- **gateway** — the shared Envoy Gateway that serves Argo CD and Semaphore.
- **homelab-automation** — Terraform for the tunnel, its routes, DNS and Cloudflare Access.
- **1password** — operator must be running to provision the `1password-cloudflared-tunnel` secret
  (`vaults/lab/items/cloudflared-tunnel`), injected as `TUNNEL_TOKEN`.
- **cert-manager** — issues the TLS certificates the Gateway terminates.

## Architecture

```
Internet
    |
    v
Cloudflare Edge (TLS termination, DDoS, WAF, bot protection, Access login)
    |  (Cloudflare Tunnel — encrypted QUIC/HTTP2)
    v
cloudflared pods (k8s, 2 replicas)
    |
    +-- argocd, semaphore  --> Envoy Gateway --> HTTPRoute --> app Service --> pod
    |
    +-- dashboard          --> load balancers --> Beszel hub (outside the cluster)
    |
    +-- pve                --> Proxmox VE (outside the cluster)
    |
    +-- anything else      --> 404
```

Routes are defined in `terraform/clouds/cloudflare/zero-trust/tunnel.tf` in homelab-automation,
one rule per hostname. There is no wildcard: a hostname without a rule gets a 404, even if its
DNS record points at the tunnel. Cloudflare Access requires a Pocket ID login on each hostname.

`resources/configmap.yaml` holds only the connector's own settings (metrics address, no
auto-update, IPv4 to the edge). cloudflared takes the tunnel from `TUNNEL_TOKEN` and its routes
from Cloudflare, so a `tunnel:` or `ingress:` block in that file would be ignored.

The ConfigMap name has no content hash, so editing it doesn't restart the pods. New settings
apply at the next restart: `kubectl rollout restart -n cloudflared deploy/cloudflared`.

See [docs/ingress-traffic-flow.md](../../../docs/ingress-traffic-flow.md) for the full
public + internal flow, including the LAN path that bypasses Cloudflare.

### Traffic flow (public, via tunnel)

```
User --> argocd.colinbruner.com
     --> Cloudflare Edge (CNAME to <TUNNEL_ID>.cfargotunnel.com)
     --> Cloudflare Access (Pocket ID login)
     --> Tunnel (encrypted)
     --> cloudflared pod
     --> Envoy Gateway (HTTPS, noTLSVerify)
     --> HTTPRoute --> argo-cd-argocd-server
```

### Traffic flow (internal/LAN, direct)

```
User --> argocd-internal.colinbruner.com
     --> DNS A record (192.168.10.240-242, MetalLB)
     --> Envoy Gateway (HTTPS, TLS terminated with Let's Encrypt cert)
     --> HTTPRoute --> argo-cd-argocd-server
```

## DNS naming convention

| Access path         | DNS pattern                       | Record type | Target                         |
| ------------------- | --------------------------------- | ----------- | ------------------------------ |
| **Public** (tunnel) | `<name>.colinbruner.com`          | CNAME       | `<TUNNEL_ID>.cfargotunnel.com` |
| **Internal** (LAN)  | `<name>-internal.colinbruner.com` | A           | `192.168.10.240-242`           |

Both kinds of record are managed by Terraform in homelab-automation: public CNAMEs in
`terraform/clouds/cloudflare/zero-trust/access.tf`, internal A records in
`terraform/clouds/cloudflare/zone/colinbruner.com/dns-records.yaml`.

## Tunnel setup

Terraform creates the tunnel. The connector only needs its token:

1. Apply `terraform/clouds/cloudflare/zero-trust` in homelab-automation. It creates the
   `homelab` tunnel, its routes, the DNS records and the Access apps.
2. Store the `homelab_tunnel_token` output in the `token` field of the 1Password item
   `vaults/lab/items/cloudflared-tunnel`. The OnePasswordItem CRD turns it into the Secret that
   is injected as `TUNNEL_TOKEN` (token-based auth — no credentials file needed).
3. If Terraform ever recreates the tunnel, update the item and restart the pods, because the old
   token stops working.

Don't edit routes in the Cloudflare dashboard or with `cloudflared tunnel route dns`: the next
Terraform apply would undo a dashboard change, and a DNS record alone only reaches the 404 rule.

## Exposing a new public service

To expose `foo.colinbruner.com` (namespace `foo`):

1. **Certificate** — add `k8s/platform/gateway/certificates/foo.yaml` with both public and
   internal SANs (`foo.colinbruner.com`, `foo-internal.colinbruner.com`).
2. **Gateway listener** — add the `certificateRef` to `k8s/platform/gateway/gateway.yaml`.
3. **Kustomization** — add the cert file to `k8s/platform/gateway/kustomization.yaml`.
4. **HTTPRoute** — add `httproute.yaml` in `k8s/apps/foo/` with both hostnames.
5. **Internal DNS** — add a `foo-internal` A record (MetalLB Gateway IP) via the Terraform
   Cloudflare config and apply it.
6. **Tunnel route, public DNS and Access** — in homelab-automation, under
   `terraform/clouds/cloudflare/zero-trust/`, add an `ingress_rule` to `tunnel.tf` (above the
   catch-all) and a `cloudflare_record`, Access application and Access policy to `access.tf`.
7. **Merge both** — ArgoCD syncs this repo, and GitHub Actions applies the Terraform.

## Security notes

- **No open inbound ports**: all public traffic flows outbound through the tunnel.
- **Internal separation**: LAN clients use `*-internal.colinbruner.com` A records pointing at
  MetalLB IPs, bypassing Cloudflare entirely.
- **Edge protections**: Cloudflare provides TLS termination, WAF, DDoS, and bot management.
- **Login at the edge**: Cloudflare Access requires Pocket ID on every public hostname. It does
  not cover the LAN path, where authentication is per-app (ArgoCD uses its own RBAC). There is
  no centralized forward-auth (ext_authz) layer at the Gateway.

## Troubleshooting

```bash
# Tunnel status / logs
kubectl get pods -n cloudflared
kubectl logs -n cloudflared -l app=cloudflared --tail=50

# Tunnel metrics
kubectl port-forward -n cloudflared deploy/cloudflared 2000:2000
curl http://localhost:2000/metrics

# Envoy proxy service and its LAN IPs
kubectl get svc -n envoy-gateway-system

# DNS checks
dig argocd.colinbruner.com CNAME
dig argocd-internal.colinbruner.com A

# Certificate status
kubectl get certificates -n gateway
kubectl describe certificate argocd-tls -n gateway
```

## Operations

- **Deploy:** Managed by ArgoCD (applicationset `apps`). Synced from this directory.
- **Verify:** See Troubleshooting above.

## Secrets

| Secret                         | Key     | Source                                                  |
| ------------------------------ | ------- | ------------------------------------------------------- |
| `1password-cloudflared-tunnel` | `token` | OnePasswordItem (`vaults/lab/items/cloudflared-tunnel`) |
