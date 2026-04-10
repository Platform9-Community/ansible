# Rolling Update

Apply OS updates to a fleet of VMs -- or a single VM -- on Private Cloud
Director in rolling batches. Updates one configurable percentage of the
fleet at a time, pausing between batches for verification.

Equivalent to vSphere Update Manager patching workflows: instead of
updating all VMs simultaneously and risking a full outage, this updates
a controlled subset at a time with a configurable failure threshold.

## What This Example Does

1. Verifies the target is Ubuntu before proceeding
2. Updates the apt package cache on each VM in the current batch
3. Checks for and reports available upgrades
4. Applies available upgrades
5. Checks if a reboot is required and optionally reboots
6. Pauses between batches (configurable)
7. Aborts if failures exceed `max_fail_percentage`

## Prerequisites

- One or more Ubuntu VMs reachable via SSH
- Ansible installed on your control node
- Network connectivity from your Ansible control node to the target VMs

## Authentication

This example connects directly to target VMs via SSH -- it does not use
the PCD API. No `clouds.yaml` is required.

## Files

| File | Description |
|---|---|
| `rolling-update.yaml` | Applies OS updates in rolling batches |

## Usage

Run against a single host (note the trailing comma):

```shell
ansible-playbook rolling-update.yaml -i "10.17.4.22," -u ubuntu --private-key ~/.ssh/id_rsa
```

Run against an inventory file:

```shell
ansible-playbook rolling-update.yaml -i inventory.ini -u ubuntu --private-key ~/.ssh/id_rsa
```

A minimal `inventory.ini` for a fleet:

```ini
10.17.4.22
10.17.4.23
10.17.4.24
```

Or with connection details embedded:

```ini
10.17.4.22 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
10.17.4.23 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
10.17.4.24 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
```

Override batch size and enable reboots:

```shell
ansible-playbook rolling-update.yaml -i inventory.ini \
  -u ubuntu --private-key ~/.ssh/id_rsa \
  -e batch_size=1 \
  -e reboot_after_update=true \
  -e pause_between_batches=30
```

Dry run (check mode -- shows what would change without applying):

```shell
ansible-playbook rolling-update.yaml -i inventory.ini --check
```

## Variables

| Variable | Default | Description |
|---|---|---|
| `batch_size` | `30%` | VMs to update per batch -- number or percentage |
| `max_fail_percentage` | `0` | Abort if this percentage of hosts fail (0 = abort on any failure) |
| `reboot_after_update` | `false` | Reboot VMs that require it after updating |
| `reboot_timeout` | `300` | Seconds to wait for VM to come back after reboot |
| `pause_between_batches` | `0` | Seconds to pause between batches (0 = no pause) |

## Notes

- When targeting a single host inline, the trailing comma after the IP is
  required -- it tells Ansible to treat the value as a host list, not a
  file path.
- `batch_size` accepts either a number (`1`, `2`) or a percentage (`30%`).
  Use `1` for maximum safety on critical fleets. When running against a
  single host, `batch_size` has no effect.
- `max_fail_percentage: 0` means Ansible will abort the entire play if
  any single host fails. Increase this if some failure is acceptable.
- `reboot_after_update` defaults to `false`. Check the output for
  "Reboot required: true" hosts and reboot them manually during a
  maintenance window if needed.