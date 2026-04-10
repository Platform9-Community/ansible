# Hardening

Apply a basic security hardening baseline to an Ubuntu VM on Private Cloud
Director. Covers SSH hardening, UFW firewall configuration, automatic security
updates, and disabling unused services.

Equivalent to applying a vSphere post-deploy customization script or a
hardening runbook after VM provisioning.

## What This Example Does

1. Updates the apt cache and installs required packages
2. Hardens SSH: disables root login, password authentication, and sets
   conservative timeouts
3. Sets a post-login message of the day via `/etc/motd`
4. Configures UFW to deny all incoming traffic except SSH
5. Enables unattended security upgrades
6. Disables unused services (cups, avahi-daemon)

## Prerequisites

- A running Ubuntu VM reachable via SSH
- A sudo-capable user on the target VM
- SSH key-based authentication configured (password auth will be disabled
  by this playbook)
- Ansible and the `community.general` collection installed:

```shell
ansible-galaxy collection install community.general
```

- Network connectivity from your Ansible control node to the target VM

## Authentication

This example connects directly to the target VM via SSH -- it does not
use the PCD API. No `clouds.yaml` is required. Provide your target host
via inventory or on the command line.

## Files

| File | Description |
|---|---|
| `harden.yaml` | Applies the hardening baseline to target VMs |

## Usage

Run against a single host inline (note the trailing comma):

```shell
ansible-playbook harden.yaml -i "10.17.4.22," -u ubuntu --private-key ~/.ssh/id_rsa
```

Run against an inventory file:

```shell
ansible-playbook harden.yaml -i inventory.ini -u ubuntu --private-key ~/.ssh/id_rsa
```

A minimal `inventory.ini` for a single host:

```ini
10.17.4.22
```

Or with connection details embedded:

```ini
10.17.4.22 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
```

## Variables

| Variable | Default | Description |
|---|---|---|
| `ssh_port` | `22` | SSH port to allow through UFW |
| `allowed_ssh_cidrs` | `["0.0.0.0/0"]` | CIDRs to allow SSH from |
| `login_banner` | See playbook | Text written to `/etc/motd`, displayed after login |

## Notes

- Run this playbook immediately after provisioning, before the VM is
  exposed to the network. Password authentication is disabled as part
  of hardening -- ensure your SSH key is injected via cloud-init or
  the `vm-provisioning-and-configuration` example first.
- The banner is written to `/etc/motd` rather than `/etc/issue.net`.
  Ubuntu cloud images use `UsePAM yes` by default, which makes the sshd
  `Banner` directive unreliable for pre-auth display. The MOTD approach
  is reliable across all Ubuntu cloud image configurations and displays
  immediately after a successful SSH login.
- The playbook checks for Ubuntu before proceeding and will abort on
  other distributions.
- Unused service tasks check whether the service exists before attempting
  to disable it, so the playbook is safe to run on minimal Ubuntu images
  that do not have cups or avahi-daemon installed.
- UFW rules are applied in order. If you need to allow additional ports,
  add `community.general.ufw` tasks before the "Enable UFW" task.
- This playbook covers a basic baseline. For CIS benchmark compliance
  or more comprehensive hardening, consider a dedicated hardening role
  such as `devsec.hardening`.
