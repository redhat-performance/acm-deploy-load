# O-Cloud Inventory Guide

This guide explains how to create Ansible inventory files and O-Cloud manifests for both
bare metal (BM) and virtual machine (VM) environments, and how to prepare SNO machines for
Image-Based Installer (IBI) disk preparation on each path.

_**Table of Contents**_

<!-- TOC -->
- [Overview](#overview)
  - [Inventory Files](#inventory-files)
  - [Topologies](#topologies)
- [Bare Metal Path](#bare-metal-path)
  - [Prerequisites](#bm-prerequisites)
  - [Step 1: Configure vars](#bm-step-1-configure-vars)
  - [Step 2: Create BM Ansible inventory](#bm-step-2-create-bm-ansible-inventory)
  - [Step 3: Create O-Cloud manifests](#bm-step-3-create-o-cloud-manifests)
  - [Step 3 (IBI): Prepare BM SNO disks](#bm-step-3-ibi-prepare-bm-sno-disks)
- [Virtual Machine Path](#virtual-machine-path)
  - [Prerequisites](#vm-prerequisites)
  - [Step 1: Configure vars](#vm-step-1-configure-vars)
  - [Step 2: Create O-Cloud manifests](#vm-step-2-create-o-cloud-manifests)
  - [Step 2 (IBI): Prepare VM SNO disks](#vm-step-2-ibi-prepare-vm-sno-disks)
<!-- /TOC -->

## Overview

### Inventory Files

Three inventory files are involved across the two paths:

**QUADS inventory file** (`cloud17_ocpinventory.json`) — produced by QUADS for a given cloud.
Lists every bare metal node with its BMC address, credentials, MAC addresses, and power
management details.

**Jetlag Ansible inventory file** (`../jetlag/ansible/inventory/cloud17.local`) — produced by
[jetlag](https://github.com/redhat-performance/jetlag) `create-inventory.yml` playbook for the
same cloud. Describes the bastion, hub control-plane nodes, optional hypervisors with VMs, and
network configuration in Ansible inventory format.

**acm-deploy-load Ansible inventory file** (`ansible/inventory/cloud17-adl.yml`) — created
by `create-bm-inventory.yml` on the BM path. Defines cluster assignments, node IP addresses,
and BMC details into Ansible host and group vars.

### Topologies

| Topology | Profile | Bare Metal | Virtual Machine |
|---|---|---|---|
| SNO | `sno-ran-du` | AI and IBI | AI and IBI |
| Compact (3-node) | `3node-ran-du` | AI only | AI only |
| Standard (3 masters + N workers) | `std-ran-du` | AI only | AI only |

Both paths (BM and VM environments) produce ProvisioningRequest and O-Cloud inventory manifests
via `ocloud-manifests.yml`. IBI disk preparation uses `ibi-prepare-bm-snos.yml` on the BM path
and `ibi-prepare-vm-snos.yml` on the VM path. Assisted-installer (AI) requires no disk
preparation.

---

## Bare Metal Path

### BM Prerequisites

- A jetlag Ansible inventory for the cloud (e.g. `../jetlag/ansible/inventory/cloud17.local`)
  with `bastion`, `controlplane`, and `worker` groups populated.
- QUADS access (API token) or a local copy of `cloud17_ocpinventory.json`.

### BM Step 1: Configure vars

Copy the sample files and fill in the BM-specific values in `ansible/vars/ocloud.yml`:

```bash
cp ansible/vars/all.sample.yml ansible/vars/all.yml
cp ansible/vars/ocloud.sample.yml ansible/vars/ocloud.yml
```

Key vars in `ansible/vars/all.yml`:

```yaml
rhacm_disconnected_registry:         # disconnected registry hostname; leave blank for connected
cluster_image_set: openshift-4.22.1  # target OCP version; drives ClusterTemplate version in manifests
seed_image_version: 4.22.0           # OCP version for IBI ISO naming and seed image (IBI path only)
ocloud_base_domain: example.lab.redhat.com  # spoke cluster base domain; bastion DNS is served for it
```

`cluster_image_set` sets the OCP version referenced in each ProvisioningRequest's ClusterTemplate.
The derived `ocloud_clustertemplate_version` converts `openshift-4.22.1` to `v4-22-1`. Set both
vars to the version installed on your seed cluster. For disconnected environments, set
`rhacm_disconnected_registry` to your bastion registry hostname so manifests reference the correct
image source.

`ocloud_base_domain` is the base domain baked into every spoke cluster's manifests, so each
cluster is reached at `api.<cluster>.<ocloud_base_domain>` and `*.apps.<cluster>.<ocloud_base_domain>`.
On the BM path, `ocloud-manifests.yml` writes matching CoreDNS records on the bastion for this
domain (see [BM Step 3](#bm-step-3-create-o-cloud-manifests)), so it must be set correctly for the
spokes to resolve and install.

Key vars in `ansible/vars/ocloud.yml`:

```yaml
lab: scalelab          # must match a key in hw_install_disk (vars/lab.yml)
cloud_name: cloud17    # sets output Ansible inventory filename and derives ocp_inventory URL

quads_api_token: ''    # bearer token for QUADS 3+ authenticated downloads
# ocp_inventory: /path/to/cloud17_ocpinventory.json  # override to use local file

bm_machine_network: "198.18.0.0/16"
bm_node_ip_offset: 7           # skip bastion + hub control-plane addresses
bm_dns_address: "198.18.0.1"
bm_default_gateway_address: "198.18.0.1"
bm_network_interface_idx: 0   # -1 selects last MAC (when using public VLAN)

ocloud_nic_interface: enp1s0   # provisioning NIC name used in generated manifests

cluster_definitions:
- profile: sno-ran-du
  count: 6
  labels: {}
```

`bm_extra_denylist_nodes` can exclude specific `pm_addr` values (failed or reserved machines)
beyond those auto-excluded from the `bastion`, `controlplane`, and `worker` groups.

### BM Step 2: Create BM Ansible inventory

Run `create-bm-inventory.yml` against the jetlag Ansible inventory. The playbook runs on
`localhost` and writes the acm-deploy-load Ansible inventory file to
`ansible/inventory/<cloud_name>-adl.yml` (e.g. `cloud17-adl.yml`).

```bash
ansible-playbook -i ../jetlag/ansible/inventory/cloud17.local \
  ansible/create-bm-inventory.yml
```

Re-run this step to recreate the Ansible inventory file after changing `cluster_definitions`,
`bm_extra_denylist_nodes`, any BM network variable (`bm_machine_network`, `bm_node_ip_offset`,
`bm_default_gateway_address`, `bm_network_interface_idx`, etc.), or the source QUADS inventory.

### BM Step 3: Create O-Cloud manifests

Pass the acm-deploy-load Ansible inventory file to `ocloud-manifests.yml`. The
`ocloud-bm-inventory` role reads the `sno`, `compact-*`, and `standard-*` groups and
assembles `ocloud_clusters` in the shape required by `ocloud-create-manifests`.

```bash
ansible-playbook -i ansible/inventory/cloud17-adl.yml \
  ansible/ocloud-manifests.yml
```

On the BM path this playbook also runs the `bm-coredns` role, which writes a CoreDNS drop-in on
the bastion (`/etc/coredns/conf.d/acm-deploy-load-spokes.conf`) with `api.<cluster>`,
`*.apps.<cluster>`, and per-node records under `ocloud_base_domain` for the `sno`/`compact`/`standard`
groups, then restarts coredns. jetlag's bastion CoreDNS has no knowledge of these spokes, so without
these records the clusters do not resolve. (The VM path already has records from jetlag, so
`bm-coredns` is skipped there.)

Manifests are written to `/root/hv-vm/` on the bastion (controlled by `hv_vm_manifests_directory`):

```
/root/hv-vm/
├── sno/
│   ├── ocloud-inventory/           # BMH, NMState, and BMC secret YAMLs
│   ├── ocloud-ai-provisioningrequest/
│   └── ocloud-ibi-provisioningrequest/   # SNO only
├── compact/
│   ├── ocloud-inventory/
│   └── ocloud-ai-provisioningrequest/
└── standard/
    ├── ocloud-inventory/
    └── ocloud-ai-provisioningrequest/
```

When `rhacm-ztp-setup.yml` is run with `setup_ocloud_ztp: true`, the `ocloud-ztp` role reads
these directories and copies the inventory and ProvisioningRequest files into the local GitOps
repo clone at `/root/rhacm-ztp/telco-reference/`. The `rhacm-ztp-setup` role then commits and
pushes the repo to Gogs so ArgoCD can consume it.

### BM Step 3 (IBI): Prepare BM SNO disks

For IBI deployments, run `ibi-prepare-bm-snos.yml` against the acm-deploy-load Ansible
inventory file. The `sno` group carries all required hostvars (`mac_address`, `ip_address`,
`bmc_address`, `install_disk`, etc.) directly from the Ansible inventory file.

Use `-f` to control concurrency for ISO generation and Redfish boot operations:

```bash
ansible-playbook -i ansible/inventory/cloud17-adl.yml \
  -f 50 ansible/ibi-prepare-bm-snos.yml
```

---

## Virtual Machine Path

### VM Prerequisites

- A jetlag Ansible inventory with a populated `hv_vm` group
  (e.g. `../jetlag/ansible/inventory/cloud30.local`).

### VM Step 1: Configure vars

```bash
cp ansible/vars/all.sample.yml ansible/vars/all.yml
cp ansible/vars/ocloud.sample.yml ansible/vars/ocloud.yml
```

Key vars in `ansible/vars/all.yml` (same as BM path):

```yaml
rhacm_disconnected_registry:         # disconnected registry hostname; leave blank for connected
cluster_image_set: openshift-4.22.1  # target OCP version; drives ClusterTemplate version in manifests
seed_image_version: 4.22.0           # OCP version for IBI ISO naming and seed image (IBI path only)
ocloud_base_domain: example.lab.redhat.com  # spoke cluster base domain
ibi_config_nic_interface: enp1s0     # NIC used in IBI prep ISO; defaults to enp1s0 (IBI path only)
```

On the VM path, bastion DNS for the spokes is provided by jetlag's CoreDNS, so `ocloud_base_domain`
must match the `base_dns_name` jetlag was configured with.

`ibi_config_nic_interface` controls the NIC configured in the IBI prep ISO for network bring-up.
Set it only when the VM NIC for IBI prep differs from the default `enp1s0`. It is separate from
`ocloud_nic_interface` in `ocloud.yml`, which controls the provisioning NIC in generated manifests.

Key vars in `ansible/vars/ocloud.yml` for the VM path:

```yaml
ocloud_nic_interface: enp1s0           # NIC interface name inside the VM

cluster_definitions:
- profile: sno-ran-du
  count: 5
  labels: {}
```

BM-specific vars (`bm_machine_network`, `bm_node_ip_offset`, etc.) are not in use on the VM path.

### VM Step 2: Create O-Cloud manifests

Pass the jetlag Ansible inventory directly. The `hv_vm` group presence triggers the
`ocloud-vm-inventory` role instead of `ocloud-bm-inventory`.

```bash
ansible-playbook -i ../jetlag/ansible/inventory/cloud30.local \
  ansible/ocloud-manifests.yml
```

Manifests are written to `/root/hv-vm/` on the bastion in the same layout as the BM path
(see [BM Step 3](#bm-step-3-create-o-cloud-manifests)), and are picked up by `rhacm-ztp-setup.yml`
in the same way.

### VM Step 2 (IBI): Prepare VM SNO disks

For IBI deployments, run `ibi-prepare-vm-snos.yml` against the jetlag Ansible inventory.
The playbook prepares a single VM as the IBI prep node, then propagates the resulting disk
image to all remaining VM SNOs.

```bash
ansible-playbook -i ../jetlag/ansible/inventory/cloud30.local \
  ansible/ibi-prepare-vm-snos.yml
```
