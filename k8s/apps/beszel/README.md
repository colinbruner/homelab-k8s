# Beszel

## Purpose

Lightweight server monitoring for the cluster. The Beszel hub provides a dashboard at `dashboard.colinbruner.com`, and agents run on every node to collect system metrics.

## How it works

This component deploys two pieces:

- **Hub** -- runs outside the cluster as an app on the TrueNAS server (`192.168.10.50:30333`). That machine is old desktop hardware and, for now, mostly serves as a local, on-site backup of the UniFi NAS. The cluster reaches it through the load balancer addresses in `resources/hub-service.yaml` (a Service + manual Endpoints on port 443), not directly. A `BackendTLSPolicy` enables TLS verification against the load balancers. An `HTTPRoute` routes `dashboard.colinbruner.com` and `dashboard-internal.colinbruner.com` through the shared Gateway to the load balancers.
- **Agent DaemonSet** -- `henrygd/beszel-agent` (pinned by version and digest) runs on every node (including control-plane nodes via tolerations). Agents use `hostNetwork`, `hostPID`, and mount `/proc`, `/sys`, `/etc/os-release`, and the containerd socket to collect system metrics. Each agent listens on host port 45876 and authenticates with a shared public key from the `beszel-agent-key` secret.

The namespace uses `privileged` pod security policy to allow the agent's host access.

When you upgrade the hub on TrueNAS, bump the agent's version and digest in `resources/agent-daemonset.yaml` to match.

## Dependencies

- **1password** -- operator must be running to provision the `beszel-agent-key` secret.
- **gateway** -- the shared Gateway and `dashboard-tls` certificate must exist for the HTTPRoute.

## Operations

- **Deploy:** Managed by ArgoCD (applicationset `apps`). Synced from this directory.
- **Change the hub address:** ArgoCD ignores `Endpoints`, so after merging a change to `resources/hub-service.yaml`, run `kubectl apply --server-side --force-conflicts -f k8s/apps/beszel/resources/hub-service.yaml`.
- **Verify:**
  ```bash
  kubectl get pods -n beszel
  kubectl get daemonset beszel-agent -n beszel
  kubectl get httproute beszel -n beszel
  ```
- **Troubleshoot:**
  ```bash
  kubectl logs -n beszel -l app=beszel-agent --tail=20
  kubectl describe endpoints beszel-hub -n beszel
  ```

## Secrets

| Secret | Key | Source |
|---|---|---|
| `beszel-agent-key` | `public_key` | OnePasswordItem (`vaults/lab/items/beszel-agent-key`) |
