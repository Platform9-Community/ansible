# Examples

Standalone Ansible examples for Private Cloud Director. Each subdirectory
corresponds to a blog post or community-contributed scenario and includes
everything needed to run it independently.

## Available Examples

| Directory | Description |
|---|---|
| [vm-provisioning-and-configuration](vm-provisioning-and-configuration/) | Provision a VM on PCD and configure the guest OS in a single playbook run |
| [vm-snapshot](vm-snapshot/) | Create and restore VM snapshots |
| [hardening](hardening/) | Apply a security hardening baseline to an Ubuntu VM |
| [rolling-update](rolling-update/) | Apply OS updates to a single VM or VM fleet in rolling batches |
| [security-group-management](security-group-management/) | Create and manage security groups and rules as code |

## Structure

Each example directory contains:

- A `README.md` explaining the example, prerequisites, and how to run it
- One or more playbook files
- Any supporting files (inventory, vars, etc.)