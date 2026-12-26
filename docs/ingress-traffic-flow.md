# Ingress Traffic Flow

How a request reaches a service in the cluster, for both **public** (internet) and
**internal** (LAN) access paths. It covers the manifests in this repo and the tunnel routes that
Terraform manages in [homelab-automation](https://github.com/colinbruner/homelab-automation).

## Overview

There are two ways in, and for apps in the cluster both end at the same Envoy Gateway:

- **Public** — `<name>.colinbruner.com` resolves to a Cloudflare Tunnel CNAME. Traffic
  enters via Cloudflare's edge and the `cloudflared` pods; **no inbound ports are open** on
  the home network.
- **Internal** — `<name>-internal.colinbruner.com` resolves to a MetalLB IP
  (`192.168.10.240-242`) on the LAN, hitting the Envoy proxy `LoadBalancer` Service directly
  and **bypassing Cloudflare entirely**.

For Argo CD and Semaphore, both paths terminate TLS at the shared Gateway and are routed by
`HTTPRoute`s that match on hostname. Two names never touch the Gateway, because what they serve
runs outside the cluster: `pve` goes to Proxmox, and `dashboard` goes through the load balancers
to the Beszel hub.

```mermaid
flowchart TD
    user([User / Browser])

    %% Public path
    user -->|"&lt;name&gt;.colinbruner.com (CNAME)"| cfedge["Cloudflare Edge\nTLS · WAF · DDoS · Access login"]
    cfedge -->|"encrypted tunnel (QUIC/HTTP2)"| cfd["cloudflared pods\nns: cloudflared · 2 replicas"]

    %% Internal path
    user -->|"&lt;name&gt;-internal.colinbruner.com (A → 192.168.10.240-242)"| metallb["MetalLB LoadBalancer IP\non LAN"]

    %% cloudflared routes (remotely managed: tunnel.tf in homelab-automation)
    cfd -->|"pve.colinbruner.com"| pve["Proxmox VE\noutside the cluster"]
    cfd -->|"dashboard.colinbruner.com"| lbs["Load balancers\noutside the cluster"]
    cfd -->|"argocd / semaphore.colinbruner.com\nhttps → :443"| envoysvc
    user -->|"dashboard-internal.colinbruner.com"| lbs
    lbs --> beszel["Beszel hub\nTrueNAS 192.168.10.50:30333"]

    metallb --> envoysvc["envoy-proxy Service\nns: envoy-gateway-system\n:80 / :443"]

    %% Gateway
    envoysvc --> gw["shared-gateway (Envoy Gateway)\nns: gateway"]

    gw -->|":80 HTTP"| redirect["http-redirect HTTPRoute\n301 → https"]
    redirect -.->|"client re-requests"| user

    gw -->|":443 HTTPS\nTLS terminated (cert-manager Secrets)"| routes{"HTTPRoute\nhostname match"}

    routes -->|"argocd[-internal].colinbruner.com"| argocd["argo-cd-argocd-server\nns: argocd :80"]
    routes -->|"semaphore[-internal].colinbruner.com"| semaphore["semaphore\nns: semaphore :3000"]

    subgraph cluster["Kubernetes cluster"]
        cfd
        envoysvc
        gw
        redirect
        routes
        argocd
        semaphore
    end
```

## Path details

### Public (via Cloudflare Tunnel)

1. **DNS** — `<name>.colinbruner.com` is a **CNAME** to `<TUNNEL_ID>.cfargotunnel.com`.
   The CNAMEs are Terraform-managed in homelab-automation
   (`terraform/clouds/cloudflare/zero-trust/access.tf`).
2. **Cloudflare Edge** — terminates the public TLS connection and applies WAF / DDoS / bot
   protection. **Cloudflare Access** requires a Pocket ID login, then the request goes over the
   encrypted tunnel.
3. **`cloudflared` pods** (`ns: cloudflared`, 2 replicas) — connect outbound to Cloudflare. The
   tunnel is remotely managed: its routes are in
   `terraform/clouds/cloudflare/zero-trust/tunnel.tf` in homelab-automation, one per hostname,
   and `resources/configmap.yaml` here holds only connector settings.
   - `argocd` and `semaphore` → the Envoy Gateway, on its LAN address.
   - `dashboard` → the load balancers, then the Beszel hub on the TrueNAS server.
   - `pve` → Proxmox.
   - catch-all → `http_status:404`. There is no wildcard rule.

### Internal (direct LAN)

1. **DNS** — `<name>-internal.colinbruner.com` is an **A** record to a MetalLB IP
   (`192.168.10.240-242`), managed via Terraform in homelab-automation. `dashboard-internal`
   and `pve-internal` are the exceptions: they point at the load balancers and at Proxmox.
2. **MetalLB** advertises the `LoadBalancer` IP for the `envoy-proxy` Service on the LAN.
   Traffic goes straight to Envoy — no Cloudflare involved.

### Shared backend (Envoy Gateway)

- **`envoy-proxy` Service** (`ns: envoy-gateway-system`) — the data-plane LoadBalancer.
  Its name is pinned via the `EnvoyProxy` `proxy-config` so cluster consumers have a stable DNS
  name. The tunnel uses its LAN address instead.
- **`shared-gateway`** (`ns: gateway`) — one Gateway with two listeners:
  - **`:80` HTTP** → `http-redirect` HTTPRoute issues a `301` to `https`.
  - **`:443` HTTPS** → terminates TLS using per-domain Secrets (such as
    `argocd-tls`) issued by cert-manager via the Let's Encrypt DNS-01 challenge.
- **`HTTPRoute`s** live in each app's directory (e.g. `k8s/apps/argocd/`) and attach to the
  Gateway's `https` listener via `parentRefs`. They match on hostname (both the public and
  `-internal` names) and forward to the app's Service.

## Notes

- There is **no centralized forward-auth (ext_authz) layer** at the Gateway. Authentication
  is per-app (e.g. ArgoCD uses its own RBAC).
- The Gateway serves **argocd** and **semaphore**. The **beszel** app also has an `HTTPRoute` for
  the two dashboard names, but DNS and the tunnel send those to the load balancers instead.
- The Gateway only terminates TLS for names with a certificate in `k8s/platform/gateway/`; add a
  Certificate + listener ref when exposing a new one.
