# Paperless (trial)

[Paperless-ngx](https://docs.paperless-ngx.com/) keeps scanned documents, reads their
text, and answers questions about them. The AI models run on the Mac mini, set up by
`macos/local-models` in homelab-automation, so no document text goes to an outside AI
service.

This is a small trial with copies. The originals stay where they are, and nothing here
backs up the copies.

```mermaid
flowchart LR
  browser["Browser at home"] -->|HTTPS| envoy["Envoy Gateway"] --> paperless
  subgraph ns["ns: paperless"]
    paperless --> postgres
    paperless --> valkey
  end
  paperless -->|"TLS + key, TCP 11443"| mini["Mac mini: Caddy, Ollama"]
  paperless -->|sign-in| pocketid["Pocket ID"]
```

- **URL:** https://paperless-internal.colinbruner.com, home network only.
- **Secrets:** `OnePasswordItem` -> Secret `paperless` (`op://lab/paperless`).
- **Storage:** documents on `paperless-media` (`nfs-collab`), the database on `nfs-csi`.
  The search indexes are in the pod and are rebuilt when it restarts.
- **Network:** the pods reach DNS, each other, the mini on one port, and Cloudflare (for
  Pocket ID). They can't reach the UNAS or the rest of the home network.
- **Memory:** it asks for about 1.2 GiB and may use up to about 3 GiB.

## Set up (before merging)

Argo CD deploys this as soon as it is on `main`, so do these first.

1. Check that one worker has 1.2 GiB unrequested and about 3 GiB really free. If not, stop here:

   ```bash
   kubectl describe nodes | grep -A 8 "Allocated resources"
   kubectl top nodes
   ```

2. In Pocket ID, create a client named `paperless` with PKCE on and this callback URL:
   `https://paperless-internal.colinbruner.com/accounts/oidc/pocket-id/login/callback/`
3. Create the 1Password item. Fill in the client ID and secret first:

   ```bash
   CLIENT_ID=...
   read -rs CLIENT_SECRET
   op item create --vault lab --category "Secure Note" --title paperless \
     "secret-key[password]=$(openssl rand -hex 48)" \
     "admin-password[password]=$(openssl rand -hex 16)" \
     "db-password[password]=$(openssl rand -hex 24)" \
     "llm-api-key[password]=$(openssl rand -hex 32)" \
     "oidc-providers[password]={\"openid_connect\":{\"OAUTH_PKCE_ENABLED\":true,\"APPS\":[{\"provider_id\":\"pocket-id\",\"name\":\"Pocket ID\",\"client_id\":\"$CLIENT_ID\",\"secret\":\"$CLIENT_SECRET\",\"settings\":{\"server_url\":\"https://auth.colinbruner.com\"}}]}}"
   ```

4. Set up the Mac mini with the README in homelab-automation `macos/local-models`. It adds
   the last field, `llm-cert`, to the item, and has the one firewall rule to create.
5. Merge. The `paperless-internal` DNS record comes from homelab-automation.

## First use

1. Sign in as `admin` with `admin-password`, open **My Profile** and connect Pocket ID.
   Later sign-ins can use Pocket ID. It can't create new users here.
2. Upload the documents on the web page. There is no watched folder.
3. Build the AI index, then ask questions in the chat:

   ```bash
   kubectl exec -n paperless deploy/paperless -c paperless -- document_llmindex rebuild
   ```

   New documents are added every night. The index is empty after the pod restarts, so run
   this again then.

Automatic title and tag suggestions may not work: they rely on a setting (`tool_choice`)
that Ollama ignores. The chat doesn't use it.

## Troubleshoot

```bash
kubectl get pods,certificate -A | grep paperless
kubectl logs -n paperless deploy/paperless -c paperless --tail=100
```

- **Pod waits in `CreateContainerConfigError` or `ContainerCreating`:** a field is missing in 1Password.
- **Chat fails but the site works:** from the pod, `curl https://192.168.1.27:11443/` should
  answer 403. A timeout points at the firewall rule, a certificate error at `llm-cert`.
- **The pod is killed for memory:** raise the limit only if the node has room.

## Remove

1. Revert the change that added this folder. Argo CD deletes the namespace and everything
   in it, but the files stay on the UNAS because the storage classes retain them.
2. Delete what was kept, after checking that the list shows only this namespace:

   ```bash
   kubectl get pv | grep 'paperless/'
   kubectl delete pv <name>   # one for each line above
   kubectl delete secret -n gateway paperless-tls
   ```

   Then delete the folder `namespaces/paperless` on the UNAS shares `k8s` and `k8s_collab`.
3. Delete the Pocket ID client and the 1Password item, and follow "Remove" in
   homelab-automation `macos/local-models`.
