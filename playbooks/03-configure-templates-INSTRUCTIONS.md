# Import and Link Custom Template

## Purpose

Imports `templates/mikrotik-custom-monitoring.yaml` and links the custom template to all hosts in the selected group.

## Before you run

Run host-group and host provisioning first. Validate the template against the target Zabbix version and installed `MikroTik by SNMP` template. Review interface regexes in `vars/monitoring.yml` and set `zabbix_allow_mutations: true`.

## Run

```bash
ansible-playbook playbooks/03-configure-templates.yml -e @vault/secrets.yml --ask-vault-pass
```

## What it does

1. Loads and renders the custom-template YAML using configured interface filters.
2. Imports templates, template linkage, items, discovery rules, and triggers with create/update rules only.
3. Does not enable delete-missing behavior.
4. Resolves the imported template ID and links it to hosts in the configured group.

## Expected result

The custom template exists once and is linked to the group’s hosts. Stop and correct the template export compatibility if Zabbix rejects the import.
