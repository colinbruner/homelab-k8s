# storage-canary

Checks every 15 minutes that a non-root pod can write, read and delete a file on
the UNAS `k8s` and `k8s_collab` shares. Each good run pings Chronos; when pings stop for 45
minutes, Chronos alerts.

| CronJob / Chronos check | Runs with group 988 | If only this one stops |
|---|---|---|
| `nfs-canary-k8s` | Yes | n/a |
| `nfs-canary-k8s-nogroup` | No | A parent directory on the share lost its open mode. Workloads now depend on group 988: see `k8s/platform/csi-nfs/README.md` |
| `nfs-canary-k8s-collab` | No | The `k8s_collab` share is failing. Apps on class `nfs-collab` are affected |

If both `k8s` checks stop, that share itself is failing for non-root pods.

The ping tokens come from the 1Password item "Chronos Backup" (Lab vault). The
canary tests its own directory and the shared `namespaces/` parent, not every
app's directory.

## Run one now

```sh
kubectl -n storage-canary create job --from=cronjob/nfs-canary-k8s canary-manual
kubectl -n storage-canary logs job/canary-manual
```
