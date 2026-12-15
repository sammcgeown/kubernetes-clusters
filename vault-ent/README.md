# Vault Enterprise (dell7040)

A second Vault cluster, Enterprise, alongside the existing OSS cluster in the
`vault` namespace. Same chart, same chart version, same HA/Raft/transit-unseal
shape. It exists for Enterprise-only features: namespaces, and the
`VaultIssuer`/`VaultClusterIssuer` resources that cert-manager needs.

| Property | Value |
| --- | --- |
| Namespace | `vault-ent` |
| Helm release | `vault-ent` (chart `vault` 0.34.0) |
| Image | `hashicorp/vault-enterprise:2.2.2-ent` |
| URL | https://vault-ent.lab.definit.co.uk |
| Replicas | 3, Raft, `setNodeId: true` |
| Auto-unseal | transit on `truenas.lab.definit.co.uk:30504`, key `dell7040-vault-ent-autounseal` |
| Storage | Longhorn, 5Gi data + 2Gi audit per pod |
| Licence | autoloaded from Secret `vault-ent-license` key `license`, synced by VSO from the OSS cluster's KV |

Argo CD Application: `apps/dell7040/vault-ent-app.yaml`. The whole `apps/dell7040`
directory is applied by the `dell7040-apps` Application, so no other registration
step is needed.

## Differences from the OSS cluster, and why

**Separate transit key.** The OSS cluster unseals with `dell7040-autounseal`.
This one uses `dell7040-vault-ent-autounseal`. Sharing a key would mean both
clusters' unseal material is one object in the TrueNAS Vault, and losing that
key or its transit mount takes out both clusters at once.

**No GitHub secrets plugin.** The `plugin_directory`, `emptyDir`, `volumeMounts`
and `extraInitContainers` from `vault/base/values.yaml` are deliberately absent.
If this instance needs the GitHub plugin, copy those four blocks across; nothing
else changes.

**Enterprise image and licence.** `server.image` points at
`hashicorp/vault-enterprise` and `server.enterpriseLicense` pulls the licence
into `VAULT_LICENSE_PATH` from the `vault-ent-license` Secret. That Secret is not
in git: a `VaultStaticSecret` creates it from
`kv/clusters/dell7040/vault-ent/license` in the OSS cluster. The Secret must
exist before the pods start, because an Enterprise binary with no licence exits
before it can unseal.

**`cluster_addr` uses `$(HOSTNAME)`.** The OSS values have a literal `HOSTNAME`
in that line rather than the interpolated variable. Worth correcting there too,
but it was left alone here rather than mixing a fix into a new cluster.

**The injector is opt-in per namespace.** The OSS instance's injector webhook has
an empty `namespaceSelector`, which matches every namespace in the cluster. If
this one did the same, both webhooks would patch the same pods and the last
write wins. So this instance's webhook only matches namespaces labelled
`vault-injector: vault-ent`:

```bash
kubectl label namespace my-app vault-injector=vault-ent
```

Leave the label off and the injector does nothing, which is the right default
while VSO is the pattern this repo actually uses. The sidecar agent image is also
the Enterprise binary, since an OSS agent cannot serve an Enterprise namespace.

## Bootstrap, in order

### 1. Transit key on the TrueNAS Vault

The seal stanza points at a key that must already exist:

```bash
vault write -f transit/keys/dell7040-vault-ent-autounseal
```

Then make sure the unseal token's policy covers it. The existing
`vault-unseal-token` was created out of band and is not in this repository, so
check whether its policy is scoped to `transit/encrypt/dell7040-autounseal` and
`transit/decrypt/dell7040-autounseal` only. If it is, either widen it (not
ideal, one token for two clusters) or issue a second token for this cluster.

### 2. Unseal token Secret in the `vault-ent` namespace

```bash
kubectl create namespace vault-ent

# Unseal token, same shape as the OSS cluster uses.
kubectl create secret generic vault-ent-unseal-token \
  --from-literal=VAULT_TOKEN='<vault-token>' \
  --namespace vault-ent
```

The unseal token is created the same way as the existing one: out of band, not
in git. Note that `extraSecretEnvironmentVars` reads a Secret in the pod's own
namespace, so the OSS cluster's `vault-unseal-token` in `vault` cannot be
referenced from here.

### 3. Licence in the OSS cluster's KV store

There is no licence material in this repo. VSO syncs it out of
`kv/clusters/dell7040/vault-ent/license` into the `vault-ent` namespace, which
means two things have to exist in the OSS Vault first: the KV entry, and a
policy plus Kubernetes auth role that lets VSO read it.

The KV field name is load-bearing. VSO copies field names into Secret keys
verbatim, and the chart reads the licence from `secretKey: license`, so the entry
must have a field called `license`:

```bash
vault kv put kv/clusters/dell7040/vault-ent/license \
  license=@license.hclic
```

The policy is scoped to that single path, nothing wider:

```hcl
path "kv/data/clusters/dell7040/vault-ent/license" {
  capabilities = ["read"]
}

path "kv/metadata/clusters/dell7040/vault-ent/license" {
  capabilities = ["read"]
}
```

And the auth role binds it to the `vault-ent-license` service account in the
`vault-ent` namespace. `audience` has to match the `audiences` list on the
`VaultAuth`, which is `vault`:

```bash
vault policy write vault-ent-license - <<EOF
path "kv/data/clusters/dell7040/vault-ent/license" {
  capabilities = ["read"]
}

path "kv/metadata/clusters/dell7040/vault-ent/license" {
  capabilities = ["read"]
}
EOF

vault write auth/kubernetes/role/vault-ent-license \
  bound_service_account_names=vault-ent-license \
  bound_service_account_namespaces=vault-ent \
  token_policies=vault-ent-license \
  audience=vault \
  token_ttl=1h
```

`vault/terraform` is where the repo normally keeps policies and roles. Add a
`vault-ent-license` entry to `namespaces` in `terraform.tfvars`, following the
existing shape there, so this is not the one policy configured by hand. Watch
the mount name: the module's example uses `secret/data/...` while this cluster
mounts KV at `kv`, and `kv/data/...` is the path that actually resolves.

### 4. Push and let Argo sync

```bash
git add vault-ent apps/dell7040/vault-ent-app.yaml
git commit -m "Add Vault Enterprise instance for dell7040"
git push
```

The three licence resources carry sync waves (-3, -2, -1) so VSO gets them
first, but nothing guarantees the Secret exists before the StatefulSet creates
its pods. If the pods come up first they sit in `CreateContainerConfigError`
until VSO creates the Secret, then start on the kubelet's next retry. No manual
intervention needed, but expect a minute of that on the first sync.

If the pods already started and crash-looped with
`licensing could not be initialized: no valid licenses found`, delete them once
the Secret exists rather than waiting:

```bash
kubectl get secret vault-ent-license -n vault-ent
kubectl delete pod -n vault-ent -l app.kubernetes.io/name=vault
```

### 5. Initialise and unseal

With transit auto-unseal the cluster unseals itself, but `vault operator init`
still has to be run once, and the recovery keys and initial root token printed.

```bash
kubectl exec -n vault-ent vault-ent-0 -- vault operator init
kubectl exec -n vault-ent vault-ent-0 -- vault operator raft list-peers
kubectl exec -n vault-ent vault-ent-0 -- vault status
```

Recovery keys go wherever the OSS cluster's keys live. Do not paste them into
this repository or into Git.

## Verification

```bash
kubectl get pods -n vault-ent                 # 3/3 Running, 0 restarts
kubectl exec -n vault-ent vault-ent-0 -- vault status
kubectl exec -n vault-ent vault-ent-0 -- vault license get
kubectl get certificate -n vault-ent           # vault-ent-public-tls READY
curl -sI https://vault-ent.lab.definit.co.uk/v1/sys/health
```

`vault license get` should report the same expiry as the licence file. If it
reports nothing, the Secret is missing or has the wrong key name, and the pod
logs will say so at start-up.

```bash
# Prove the sync worked, rather than inferring it from a running pod.
kubectl get vaultstaticsecret vault-ent-license -n vault-ent
kubectl get secret vault-ent-license -n vault-ent -o jsonpath='{.data.license}' \
  | base64 -d | head -c 40
```

## Rotating the licence

This is the part the SealedSecret route did badly and the VSO route does well:

```bash
vault kv put kv/clusters/dell7040/vault-ent/license license=@new-license.hclic
```

VSO picks it up within `refreshAfter` (an hour), rewrites the Secret, and the
kubelet updates the mounted file. Vault still does not read a licence file
except at start-up or on an explicit reload, so the last step is per node,
standbys first:

```bash
for pod in vault-ent-1 vault-ent-2 vault-ent-0; do
  kubectl exec -n vault-ent $pod -- vault write -force sys/config/reload/license
done
kubectl exec -n vault-ent vault-ent-0 -- vault license get
```

Reloading beats restarting here: a restart of the leader costs a Raft election,
and reload leaves the cluster serving throughout. Do the standbys first for the
same reason, so a bad licence is caught one node at a time.

## What this couples together

The Enterprise cluster's ability to start now depends on three other things:
VSO, the OSS Vault, and that one KV entry. That is the price of having no secret
material in git, and it is worth being explicit about:

- If the OSS Vault is down or sealed, `vault-ent` pods that restart cannot get
  their licence and will not start. Bytes already mounted keep working, so a
  running cluster survives an OSS Vault outage; a restart during one does not.
- Deleting the `VaultStaticSecret` deletes the Secret it owns, and the pods will
  fail on their next restart. Deleting the KV entry has the same effect.
- The unseal path is already independent (transit on TrueNAS), so this does not
  add a second unseal dependency, only a licence one.

If that coupling is unwanted on the cluster that must always come back, keep a
sealed copy of the licence as well and treat the VSO sync as the convenient
path rather than the only one. Both cannot own the same Secret name, so it would
be `vault-ent-license-sealed` mounted alongside, or a documented offline copy
outside the cluster.

## Using this for cert-manager issuers

The plan is in [[Vault PKI with cert-manager and VSO]]. Two blockers to clear
before that work starts:

- **VSO is on 1.4.0** (`vault-secrets-operator/base/kustomization.yaml`), and
  `VaultIssuer`/`VaultClusterIssuer` need 2.0.0 or later. That is an upgrade of
  the existing operator, not part of this cluster.
- **The issuer resources bind to a `VaultConnection`.** The operator's
  `defaultVaultConnection` points at `vault.vault.svc.cluster.local:8200`, which
  is the OSS cluster. A second `VaultConnection` for
  `vault-ent-active.vault-ent.svc.cluster.local:8200` is what the issuer should
  reference.

## If you move to an IBM Passport Advantage licence

PAO keys hold multiple entitlements and Vault refuses to start without being
told which one to use. That needs a `license_entitlement` stanza in the server
config, alongside the autoloaded licence:

```hcl
license_entitlement {
  edition = "premium"
}
```

The values to use are the `Edition` and `Add On` values reported by
`vault license inspect <license.hclic>`. HashiCorp-issued licences do not need
this stanza.