# Zabbix Plug-and-Play Automation

Ansible automation for provisioning MikroTik SNMP hosts in Zabbix, importing one
custom monitoring template, creating notification actions, aggregating item names
and keys, and producing an observed deployment report.

## Safety model

All API mutations are disabled by default (`zabbix_allow_mutations: false`).
Read-only API calls still require a valid token. Set the flag to `true` only after
validating a non-production target and reviewing the configured host group, hosts,
template, and action recipients. The playbooks use HTTPS and certificate
validation; neither is disabled by this project.

No Zabbix identifier is hard-coded. Group, host, template, trigger, user-group,
media-type, and action IDs are retrieved with JSON-RPC at run time.

## Prerequisites

- Python 3.9+ and Ansible Core compatible with `community.zabbix` 4.x.
- A Zabbix 6.0+ test environment reachable through HTTPS and an API token with
  only the required permissions.
- The official `MikroTik by SNMP` template installed on the target Zabbix server.
- A Zabbix server or proxy able to perform SNMP and ICMP checks.

Install the pinned collection:

```bash
ansible-galaxy collection install -r requirements.yml
```

## Configuration and Vault setup

1. Set the real endpoint in `config/zabbix.yml`; leave certificate validation on.
2. List routers in `config/hosts.yml`. Keep each SNMP community as a Vault
   variable reference.
3. Compare the target's export of `MikroTik by SNMP` with `config/monitoring.yml`.
   Update discovery and built-in-trigger names before enabling template import.
4. Create and encrypt secrets:

```bash
cp vault/secrets.example.yml vault/secrets.yml
ansible-vault encrypt vault/secrets.yml
```

5. Run commands with `-e @vault/secrets.yml --ask-vault-pass` (or your approved
   Vault identity). The repository intentionally does not ship live secrets.

The supplied custom template is a Zabbix 7.0 YAML baseline. Its interface LLD is
a self-contained fallback because an inherited LLD rule cannot be safely assumed
without the official-template export. Validate the item keys, LLD OIDs, template
schema, and trigger expressions against the target before import. It defines the
three requested trigger types and exposes macros for interface classification.

## Execution

Start with read-only aggregation only after creating the host group and hosts.
For changes, first review the target and set `zabbix_allow_mutations: true` in an
approved override file, then run:

```bash
ansible-playbook playbooks/main.yml -e @vault/secrets.yml --ask-vault-pass
```

Each phase is independently executable:

```bash
ansible-playbook playbooks/01-provision-hostgroup.yml -e @vault/secrets.yml --ask-vault-pass
ansible-playbook playbooks/02-provision-hosts.yml -e @vault/secrets.yml --ask-vault-pass
ansible-playbook playbooks/03-configure-templates.yml -e @vault/secrets.yml --ask-vault-pass
ansible-playbook playbooks/04-aggregate-items.yml -e @vault/secrets.yml --ask-vault-pass
ansible-playbook playbooks/05-configure-triggers.yml -e @vault/secrets.yml --ask-vault-pass
ansible-playbook playbooks/06-configure-actions.yml -e @vault/secrets.yml --ask-vault-pass
ansible-playbook playbooks/07-verify-deployment.yml -e @vault/secrets.yml --ask-vault-pass
```

## Outputs

- `reports/items/aggregated-items.json` and `.csv` contain exactly `name` and
  `key_`. Identical rows are intentionally retained because host identity is not
  part of the requested output.
- `reports/verification/deployment-verification.json` contains actual API results
  gathered by the verification playbook.

Reports use restrictive `0600` permissions because names and item keys may expose
infrastructure details.

## Validation and rollback

Run static checks before connecting to Zabbix:

```bash
ansible-playbook playbooks/main.yml --syntax-check
ansible-lint
```

Run provisioning twice in a non-production environment and inspect the second
run for unintended changes. A successful API configuration does not prove that
notifications work: run a controlled trigger test before declaring alert delivery
operational.

Rollback is intentionally manual and scoped: disable or remove only the managed
actions/templates/hosts after reviewing their dynamically resolved IDs. This
project never enables delete-missing import behavior and has no bulk-delete task.
