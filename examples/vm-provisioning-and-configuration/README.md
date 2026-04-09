# VM Provisioning and Configuration

Provision a VM on Private Cloud Director and configure the guest OS in a
single Ansible playbook run using the `openstack.cloud` collection.

From the blog post:
Automating Private Cloud Director: Ansible for Provisioning and Configuration

## What This Example Does

1. Creates a security group with SSH and ICMP ingress rules
2. Uploads an SSH key pair to PCD
3. Deploys a volume-backed VM
4. Waits for SSH to become available
5. Installs and starts Nginx on the guest OS

## Prerequisites

- A running Private Cloud Director environment (Community Edition works)
- An image named `Ubuntu 22.04` in the PCD image library
- The `m1.medium.vol` flavor available in your environment
- A physical network named `vmnet`
- An SSH key pair at `~/.ssh/id_rsa` / `~/.ssh/id_rsa.pub`
- Ansible, openstacksdk, and the openstack.cloud collection installed
- Network connectivity from your Ansible control node to PCD and to the VMs it creates

## Authentication

This example uses a `clouds.yaml` file. Create `~/.config/openstack/clouds.yaml`:

```yaml
clouds:
  pcd:
    auth:
      auth_url: https://<your-pcd-fqdn>/keystone/v3
      username: your-admin-user@example.com
      password: yourpassword
      project_name: service
      user_domain_name: default
      project_domain_name: default
    region_name: RegionOne
    identity_api_version: 3
    verify: false
```

Alternatively, source your RC file from **Settings > API Access** and remove
all `cloud:` parameters from the playbook tasks.

## Files

| File | Description |
|---|---|
| `deploy-and-configure.yaml` | Main playbook: provisions the VM and configures the guest OS |
| `teardown.yaml` | Removes all resources created by the main playbook |

## Usage

Deploy:

```shell
ansible-playbook deploy-and-configure.yaml
```

Tear down:

```shell
ansible-playbook teardown.yaml
```

## Notes

- The playbook boots from a new volume (`boot_from_volume: true`) and sets
  `terminate_volume: true` so the volume is cleaned up when the VM is deleted
- A 30-second pause after the SSH port check accounts for cloud-init
  completing key injection before Play 2 attempts to connect
- IP extraction uses `vm_result.server.addresses[network_name][0].addr`
  rather than `access_ipv4`, which is not reliably populated on
  provider networks with volume-backed VMs