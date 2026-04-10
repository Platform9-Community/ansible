# VM Snapshot

Create and restore VM snapshots on Private Cloud Director using the
`openstack.cloud` collection and OpenStack CLI. Equivalent to taking and
reverting VM snapshots in vSphere before and after risky changes.

## What This Example Does

**snapshot.yaml:**
1. Creates a snapshot of an existing VM as an image in the PCD image library
2. Names the snapshot with a timestamp for easy identification
3. Outputs the snapshot image ID and status from the create operation

**restore.yaml:**
1. Verifies the target snapshot image exists before proceeding
2. Deletes the existing VM
3. Deploys a new VM from the snapshot image on the original network
4. Outputs the restored VM's new IP address

## Prerequisites

- A running Private Cloud Director environment
- An existing VM to snapshot
- Ansible, openstacksdk, and the openstack.cloud collection installed
- The OpenStack CLI installed and configured (`openstack` command)
- For restore: a security group already created in PCD
- Network connectivity from your Ansible control node to PCD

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

## Files

| File | Description |
|---|---|
| `snapshot.yaml` | Creates a snapshot of an existing VM |
| `restore.yaml` | Restores a VM from a snapshot image |

## Usage

Create a snapshot:

```shell
ansible-playbook snapshot.yaml -e vm_name=your-vm-name
```

Restore from a snapshot:

```shell
ansible-playbook restore.yaml \
  -e vm_name=your-vm-name \
  -e snapshot_name=your-snapshot-name \
  -e security_group_name=your-sg-name
```

Restore with SSH key injection on first boot (optional):

```shell
ansible-playbook restore.yaml \
  -e vm_name=your-vm-name \
  -e snapshot_name=your-snapshot-name \
  -e security_group_name=your-sg-name \
  -e key_name=your-key-name
```

## Notes

- Snapshots are stored as images in the PCD image library and can be
  viewed under **Image Library** in the PCD UI.
- The snapshot name defaults to `<vm-name>-snapshot-<timestamp>`. Override
  with `-e snapshot_name=my-name` if you want a specific name.
- `restore.yaml` is destructive -- it deletes the existing VM before
  creating the restored one. Confirm the snapshot is valid before running.
- **The restored VM receives a new IP address and MAC address.** Neutron
  does not allow claiming a fixed IP while the original VM still holds it,
  and deleting the VM first releases the IP back to the subnet pool with no
  guarantee of reassignment. If a static IP is required, assign a fixed IP
  to the VM after restore using `openstack server add fixed ip`.
- **`key_name` is optional.** The SSH key is already embedded in the
  snapshot image from the original VM's provisioning. Specifying it causes
  cloud-init to re-inject it on first boot, which is harmless and useful
  as a safety net if the original key injection was incomplete.
- **Snapshot consistency depends on whether the QEMU Guest Agent is
  installed and running in the VM.** Without it, the snapshot is
  crash-consistent -- the disk is captured mid-flight, equivalent to
  pulling the power cord. Journaling filesystems (ext4, XFS) will replay
  cleanly on restore, but in-memory writes that hadn't been flushed are
  lost. With the guest agent present and `hw_qemu_guest_agent=yes` set in
  the image metadata, Nova freezes the guest filesystem before capturing
  the disk and thaws it after, producing a filesystem-consistent snapshot.
  Either way, snapshots are not application-consistent -- databases or
  other apps with in-flight transactions may still require crash recovery
  on first boot after restore.
- Unlike vSphere snapshots, PCD snapshots are full image copies, not
  incremental delta files. They consume storage proportional to the VM's
  disk usage.
- Snapshot creation time depends on VM disk size and storage performance.
  The playbook waits up to 300 seconds for completion.
