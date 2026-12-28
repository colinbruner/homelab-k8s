# CSI NFS

## Purpose

Provides dynamic NFS PVC provisioning for the cluster. Workloads that need persistent storage backed by the UNAS NFS server create PVCs against the StorageClasses defined here, and the CSI driver provisions subdirectories automatically.

## How it works

The `csi-driver-nfs` Helm chart (v4.11.0) deploys the NFS CSI driver (controller + node DaemonSet) into the `csi-nfs` namespace. Three StorageClasses are created:

- **`nfs-collab`** -- the default choice for apps. Dynamic provisioning under `/var/nfs/shared/k8s_collab`, a Collaborative share. Subdirectory pattern: `namespaces/<namespace>/<pvc-name>`. Pods need no `fsGroup` or extra group. Don't use it for an image that runs `chown` on its data or checks who owns it.
- **`nfs-csi`** -- dynamic provisioning under `/var/nfs/shared/k8s` on UNAS (`192.168.10.5`). Subdirectory pattern: `namespaces/<namespace>/<pvc-name>`. Sets `mountPermissions: "0777"`, so provisioned subdirectories are created world-writable regardless of the export's squash mapping (see `docs/kopia-cutover-runbook.md` for the incident that motivated this). Use it only for workloads that need real file ownership, such as Postgres.
- **`nfs-csi-buckets`** -- dynamic provisioning under `/var/nfs/shared/buckets`. Subdirectory pattern: `<namespace>/<pvc-name>`.

All use NFSv3 with `nolock`. UniFi Drive supports NFSv4.1 since 4.6.4, but it is untested here.

The controllers run on workers only (see `values.yaml`). Reclaim policy is `Retain`. Switching a volume to `Delete` doesn't remove its files on its own: the driver ignores `nolock` when deleting, so the mount fails.

### UNAS export behaviour (read this before adding an NFS workload)

Squash is a per-share choice in UniFi Drive. Subtree checking is always on.

| Share type | Squash | What it means for pods |
|---|---|---|
| Collaborative | `all_squash` | Every request runs as one NAS user (977:988), so any uid can read and write. `chown` does not work |
| Isolated | `no_root_squash` | The pod's own uid applies, so file owners and parent directory modes matter. Can't be changed back |

`k8s` (class `nfs-csi`) is Isolated; `k8s_collab` (class `nfs-collab`) and `buckets` (class `nfs-csi-buckets`) are Collaborative. The notes below apply to Isolated shares.

- **Subtree checking:** for each request the server walks the parent directories up to the export root as the client's uid. If a parent directory blocks that uid, the client gets **`Stale file handle` (ESTALE), not "permission denied"**. Root works; non-root fails.
- **Who owns the parents:** some older directories under `namespaces/` belong to `unifi-drive-nfs:unifi-drive` (977:988). They were mode `770` until they were opened by hand on 2026-12-27.
- **The rule:** every non-root pod that mounts a volume on `k8s` sets `supplementalGroups: [988]` (unifi-drive) in its pod `securityContext`, alongside `fsGroup`. Kopia, etcd-backup and semaphore do this.
- **Why `no_root_squash` matters:** it lets the csi-nfs controller (root) create the provisioned subdirectories, and lets kubelet (root) apply `fsGroup` ownership on the volume (the driver's `fsGroupPolicy` is `File`). No workload here runs as root on these exports; sftp runs as root, but on the separate `scans` export.
- **Diagnosing:** mount the same path as uid 0 and as the workload's uid. If only the non-root mount gets ESTALE, look at the permissions of the parent directories on the UNAS.

Incident and design notes: Notion, "UNAS NFS storage for Kubernetes: design".

## Dependencies

- The UNAS NFS server (`192.168.10.5`) must be reachable and exporting the expected paths.
- No other platform components required.

## Operations

- **Deploy:** Managed by ArgoCD (applicationset `platform`). Synced from this directory.
- **Verify:**
  ```bash
  kubectl get pods -n csi-nfs
  kubectl get storageclasses nfs-collab nfs-csi nfs-csi-buckets
  kubectl get pvc -A --field-selector=spec.storageClassName=nfs-csi
  ```
- **Troubleshoot:**
  ```bash
  kubectl logs -n csi-nfs -l app=csi-nfs-controller --tail=50
  kubectl describe pvc <name> -n <namespace>
  ```

## Secrets

None.
