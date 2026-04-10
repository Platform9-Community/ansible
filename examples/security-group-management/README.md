# Security Group Management

Create and manage security groups and rules on Private Cloud Director using
Ansible. Define your security groups as a data structure in the playbook
vars and run to converge -- add, remove, or modify rules and re-run to
apply changes.

Equivalent to managing NSX distributed firewall rules or vSphere port group
security policies as code.

## What This Example Does

1. Creates three security groups: `web-sg`, `db-sg`, and `ops-sg`
2. Applies all rules defined in the `security_groups` variable
3. Reports the number of rules active on each group

## Prerequisites

- A running Private Cloud Director environment
- Ansible, openstacksdk, and the openstack.cloud collection installed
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
| `manage-security-groups.yaml` | Creates security groups and applies all defined rules |
| `teardown.yaml` | Removes all security groups created by the main playbook |

## Usage

Apply security groups:

```shell
ansible-playbook manage-security-groups.yaml
```

Tear down:

```shell
ansible-playbook teardown.yaml
```

## Customizing Security Groups

Edit the `security_groups` variable in `manage-security-groups.yaml` to
define your own groups and rules. The structure is:

```yaml
security_groups:
  - name: my-sg
    description: "My security group"
    rules:
      - protocol: tcp
        port_range_min: 8080
        port_range_max: 8080
        remote_ip_prefix: "10.0.0.0/8"
        direction: ingress
```

Re-run the playbook after editing to apply changes. The playbook is
idempotent -- existing rules that match the desired state are left unchanged.

## Notes

- PCD does not support removing individual rules via the `openstack.cloud`
  collection's `security_group_rule` module when `state: absent` -- rules
  are identified by their properties, not a name. To remove a rule, delete
  and recreate the security group using `teardown.yaml` followed by
  `manage-security-groups.yaml`.
- The `subelements` filter is used to loop over rules within each security
  group in a single task, keeping the playbook concise regardless of how
  many groups or rules are defined.
- `port_range_min` and `port_range_max` are omitted for ICMP rules using
  `default(omit)` -- the PCD API does not accept port ranges for ICMP.
