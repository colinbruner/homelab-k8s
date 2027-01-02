# nfs-guardrails

Keeps pods from reaching the UNAS (`192.168.10.5`) except through a PVC.

| Rule | What it stops |
|---|---|
| `no-inline-nfs` (ValidatingAdmissionPolicy, whole cluster) | Pods that mount a share directly with an `nfs:` volume |
| `block-unas-egress` (NetworkPolicy, one per namespace) | Pods that connect to the UNAS over the network |

The network policies only work while Talos runs Flannel with
`kubeNetworkPoliciesEnabled: true` (homelab-talos).

## Adding a namespace

Add a copy of `block-unas-egress` for it. A namespace without one is not covered.

Not covered on purpose:

- `unifi-drive-mcp`, `unifi-mcp`, `icloud-mail-mcp`: their own policies already
  allow only DNS, HTTPS, IMAPS and the Cloudflare tunnel.
- `paperless`: its own policy allows only DNS, its own pods, the Mac mini and
  Cloudflare. Adding `block-unas-egress` there would widen it.
- `kube-system`, and any pod with `hostNetwork: true`: network policies do not
  apply to host-network pods.

## Test

From a pod in a covered namespace, `nc -z -w 3 192.168.10.5 2049` must fail.
