# CSI NFS

## Purpose

Provides dynamic NFS PVC provisioning for the cluster. Workloads that need persistent storage backed by the UNAS NFS server create PVCs against the StorageClasses defined here, and the CSI driver provisions subdirectories automatically.

## How it works

The `csi-driver-nfs` Helm chart (v4.11.0) deploys the NFS CSI driver (controller + node DaemonSet) into the `csi-nfs` namespace. Three StorageClasses are created:

- **`nfs-csi`** -- dynamic provisioning under `/var/nfs/shared/k8s` on UNAS (`192.168.10.5`). Subdirectory pattern: `namespaces/<namespace>/<pvc-name>`. Sets `mountPermissions: "0777"`, so provisioned subdirectories are created world-writable regardless of the export's squash mapping -- this is the default choice for workloads running as a fixed non-root UID (see `docs/kopia-cutover-runbook.md` for the incident that motivated this).
- **`nfs-csi-root`** -- same server/share/subdirectory pattern as `nfs-csi`, but no forced `mountPermissions` (`"0"`, i.e. driver default). Subdirectory ownership follows whatever the UNAS export's squash/root mapping produces at provision time. Use only when a workload has a genuine need for root-owned NFS storage; StorageClass parameters can't be overridden per-PVC, so this exists as a separate opt-in class.
- **`nfs-csi-buckets`** -- dynamic provisioning under `/var/nfs/shared/buckets`. Subdirectory pattern: `<namespace>/<pvc-name>`.

All use NFSv3 with `nolock` (UNAS does not support NFSv4). Reclaim policy is `Retain`.

### UNAS export behaviour (read this before adding an NFS workload)

UniFi Drive generates the exports itself and offers no squash or subtree option. As of 2026-12, `exportfs -v` on the UNAS shows `no_root_squash,no_all_squash` and subtree checking on (no `no_subtree_check`) for every client.

- **Subtree checking:** for each request the server walks the parent directories up to the export root as the client's uid. If a parent directory blocks that uid, the client gets **`Stale file handle` (ESTALE), not "permission denied"**. Root works; non-root fails.
- **Who owns the parents:** UniFi Drive owns some parent directories under `namespaces/` and leaves them at `770 unifi-drive-nfs:unifi-drive` (977:988).
- **The rule:** every non-root pod that mounts a UNAS volume sets `supplementalGroups: [988]` (unifi-drive) in its pod `securityContext`, alongside `fsGroup`. Kopia, etcd-backup and semaphore do this.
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
  kubectl get storageclasses nfs-csi nfs-csi-root nfs-csi-buckets
  kubectl get pvc -A --field-selector=spec.storageClassName=nfs-csi
  ```
- **Troubleshoot:**
  ```bash
  kubectl logs -n csi-nfs -l app=csi-nfs-controller --tail=50
  kubectl describe pvc <name> -n <namespace>
  ```

## Secrets

None.
