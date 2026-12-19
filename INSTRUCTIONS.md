# Running the Zabbix Plug-And-Play Automation Project

## 1. Prerequisites

Run the commands from the project root (the directory containing `ansible.cfg` and `playbooks/`):

```bash
cd /path/to/Automation-Zabbix
```

You need:

- Ansible Core and Python 3.9 or later.
- Network access to the target Zabbix HTTPS API.
- A Zabbix API token with the required host, template, trigger, action, and report-read permissions.
- The official `MikroTik by SNMP` template installed in Zabbix.
- A Zabbix server or proxy capable of SNMP and ICMP checks.

Install the required collection:

```bash
ansible-galaxy collection install -r requirements.yml
```

## 2. Configure the project

1. Update `config/zabbix.yml` with the Zabbix API endpoint and matching HTTPAPI host, port, and URL path. Keep `zabbix_validate_certs: true`.
2. Add each MikroTik router in `config/hosts.yml`.
3. Review `config/monitoring.yml` against the installed official MikroTik template. In particular, set the actual discovery-rule and built-in-trigger names.
4. Create the encrypted Vault file:

```bash
cp vault/secrets.example.yml vault/secrets.yml
ansible-vault encrypt vault/secrets.yml
```

Populate it with the API token and referenced SNMP community variables. Do not commit this file.

## 3. Validate before connecting

Run static validation first:

```bash
ansible-playbook playbooks/main.yml --syntax-check
ansible-lint
```

All mutations are disabled by default. Review the target settings, then set `zabbix_allow_mutations: true` only in a non-production override file or approved test configuration.

## 4. Run individual phases

Provide the Vault variables on every command:

```bash
ansible-playbook playbooks/01-provision-hostgroup.yml -e @vault/secrets.yml --ask-vault-pass
ansible-playbook playbooks/02-provision-hosts.yml -e @vault/secrets.yml --ask-vault-pass
ansible-playbook playbooks/03-configure-templates.yml -e @vault/secrets.yml --ask-vault-pass
ansible-playbook playbooks/04-aggregate-items.yml -e @vault/secrets.yml --ask-vault-pass
ansible-playbook playbooks/05-configure-triggers.yml -e @vault/secrets.yml --ask-vault-pass
ansible-playbook playbooks/06-configure-actions.yml -e @vault/secrets.yml --ask-vault-pass
ansible-playbook playbooks/07-verify-deployment.yml -e @vault/secrets.yml --ask-vault-pass
```

`04-aggregate-items.yml` is read-only. The other provisioning/configuration playbooks require the explicit mutation approval flag when they need to create or update Zabbix objects.

## 5. Full deployment

After successful testing of the individual phases, run the complete workflow in order:

```bash
ansible-playbook playbooks/main.yml -e @vault/secrets.yml --ask-vault-pass
```

## 6. Review outputs

- `reports/items/aggregated-items.json`
- `reports/items/aggregated-items.csv`
- `reports/verification/deployment-verification.json`

The item exports contain only `name` and `key_`; duplicate rows are expected when different hosts expose identical values. Reports have restrictive permissions because they may reveal infrastructure details.

## 7. Rollback

There is no bulk-delete or delete-missing operation. To roll back, review the dynamically resolved Zabbix IDs and manually disable or remove only the managed actions, template links, template, or hosts that were intentionally created. Perform this in accordance with the change-management process.
