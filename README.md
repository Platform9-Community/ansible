# Platform9 Community Ansible Resources

Community-contributed Ansible configurations, playbooks, and examples for
[Private Cloud Director](https://platform9.com/private-cloud-director/).

## Contents

- [examples/](examples/) — Standalone Ansible examples from Platform9 blog
  posts and community contributions

## Prerequisites

Most examples in this repo require:

- Ansible 2.9+
- [openstacksdk](https://pypi.org/project/openstacksdk/)
- The [openstack.cloud](https://docs.ansible.com/projects/ansible/latest/collections/openstack/cloud/index.html) Ansible collection
- A running Private Cloud Director environment

Install the collection:

```shell
pip3 install ansible openstacksdk
ansible-galaxy collection install openstack.cloud
```

## Contributing

Contributions are welcome. Please include a README in your example directory
that explains what the example does, what prerequisites it requires, and how
to run it.

## License

[Apache 2.0](LICENSE)