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
| Licence | autoloaded from Secret `vault-ent-license` key `license` |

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
into `VAULT_LICENSE` from the `vault-ent-license` Secret. The Secret must exist
before the pods start, because an Enterprise binary with no licence exits before
it can unseal.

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

### 2. Two Secrets in the `vault-ent` namespace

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

The licence is sealed into git like every other secret in this repo:

```bash
kubectl create secret generic vault-ent-license \
  --from-file=license=license.hclic \
  --namespace vault-ent \
  --dry-run=client -o yaml > license-secret.yaml

kubeseal --format yaml < license-secret.yaml \
  > vault-ent/overlays/dell7040/vault-ent-license-sealedsecret.yaml

rm license-secret.yaml
```

That overwrites the placeholder file, so the header comment goes with it. Then
uncomment `vault-ent-license-sealedsecret.yaml` in
`vault-ent/overlays/dell7040/kustomization.yaml` and commit. The resource carries
`argocd.argoproj.io/sync-wave: "-1"` so the Secret lands before the StatefulSet
on the first sync.

Order matters: if the licence SealedSecret is not in place, the pods crash-loop
with `licensing could not be initialized: no valid licenses found` and will not
recover on their own once you push it, because a crash-looping pod does not
re-read the Secret until the kubelet restarts the container. It usually
recovers, but deleting the pods is faster than waiting.

### 3. Push and let Argo sync

```bash
git add vault-ent apps/dell7040/vault-ent-app.yaml
git commit -m "Add Vault Enterprise instance for dell7040"
git push
```

### 4. Initialise and unseal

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