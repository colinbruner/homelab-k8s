# etcd-backup

Takes an etcd snapshot of the Talos control plane every 6 hours.

- **Where:** UNAS `/var/nfs/shared/k8s_system/etcd-snapshots`,
  named `etcd-YYYYMMDDTHHMMSSZ.snapshot`. The job deletes copies older than
  14 days. Only control planes can write there. The share is Collaborative, so
  Kopia can read the files even though they are mode `0600`.
- **Off-site:** the Kopia `etcd-system` source in `k8s/apps/backup` snapshots that
  folder to GCS daily at 04:45.
- **How:** a CronJob pod runs on a control-plane node and calls the Talos API
  on that node's own IP with `talosctl etcd snapshot`. Its talosconfig comes
  from a Talos `ServiceAccount` limited to the `os:etcd:backup` role.
- **Alerting:** each good run pings the Chronos check `etcd-snapshot`. If pings
  stop, Chronos alerts.

## Prerequisites (homelab-talos)

The control planes need `machine.features.kubernetesTalosAPIAccess`, allowing
role `os:etcd:backup` from namespace `etcd-backup`, plus a host firewall rule
allowing TCP 50000 from the pod CIDR. Until then the `talos.dev` CRD doesn't
exist and the CronJob fails, because its secret is missing.

## Run one now

```sh
kubectl -n etcd-backup create job --from=cronjob/etcd-snapshot etcd-snapshot-manual
kubectl -n etcd-backup logs job/etcd-snapshot-manual -c store
```

## Restore (disaster recovery)

See the Talos docs, "Disaster Recovery". In short: with every control plane
reset, bootstrap one node from a snapshot:

```sh
talosctl -n 192.168.10.21 bootstrap --recover-from=./etcd-<timestamp>.snapshot
```
