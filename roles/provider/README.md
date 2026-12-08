# Provider role

Installs the pinned Akash provider stack and its Gateway API dependencies:

- Optional in-cluster Akash node (disabled by default; the provider targets a public RPC)
- Envoy Gateway and experimental Gateway API CRDs
- cert-manager and wildcard/default TLS secrets
- Akash Gateway
- hostname and inventory operators
- provider CRDs and provider chart
- maintenance cron jobs on the provider node (`akash-delete-failed-pods`,
  `akash-force-new-replicasets`), which rely on `/root/.kube/config`

The provider defaults to the public Akash RPC proxy (`node: https://rpc.akt.dev/rpc`), so no in-cluster full node is installed out of the box.
To run your own node instead, set `install_akash_node: true`.
That installs the `akash-node` chart and points the provider at the in-cluster service (`http://akash-node-1:26657`) automatically.

Chart and application versions are centralized in `versions.yml`. The Gateway API
CRDs come from the Envoy Gateway CRD chart of the same version (`envoy_gateway_version`).

Envoy Gateway runs in GatewayNamespace mode: the Envoy proxy is a DaemonSet in
`akash-gateway` on host ports 80/443/8443/8444, configured by the `akash-gateway`
chart. Provider v0.17 supports only Envoy Gateway and NGINX Gateway Fabric (not
ingress-nginx).

This role installs new providers. To move an existing provider from NGINX Gateway
Fabric to Envoy Gateway, follow the
[Envoy Gateway migration guide](https://akash.network/docs/providers/operations/envoy-gateway-migration/).

Persistent storage is opt-in. When `has_persistent_storage` is true, the role
requires the exact Akash-labelled `storage_class_name` and proves that it can
provision and mount a temporary PVC before advertising it. The role does not
assume Rook-Ceph was installed; any compatible, working StorageClass may satisfy
this contract.

The rendered `/root/provider/provider.yaml` uses current provider attribute
names, including `location-region`, `capabilities/cpu`, `capabilities/memory`,
`cuda`, explicit feature flags, and audit contact/location fields. Shared-memory
storage (`ram`) is enabled for every provider. Persistent storage and GPU
attributes are emitted only when their installation and validation succeed.
The setup wizard derives the accepted `location-region`, country, city, and UTC
attributes from node 1 when possible, detects its CPU architecture, vendor, DDR
generation, and ECC capability, and maps NVIDIA PCI IDs to canonical Akash GPU
model, memory, and interface attributes instead of relying on guessed defaults.

The generated provider file is mode `0600`, and Ansible suppresses the template
task output because it contains wallet credentials. For production TLS, select
Cloudflare or Google Cloud DNS-01 in the setup wizard; self-signed wildcard TLS
is a temporary bootstrap option.

Run manually with:

```bash
ansible-playbook -i .generated/inventory/hosts.ini playbooks.yml --tags provider
```

Reapply only the maintenance cron jobs with `--tags provider-crons`.
