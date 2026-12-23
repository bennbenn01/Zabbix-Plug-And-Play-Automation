# Provision MikroTik Hosts

## Purpose

Creates or reconciles the configured MikroTik Zabbix hosts, their SNMP interfaces, host-group membership, and link to the official `MikroTik by SNMP` template.

## Before you run

Complete host-group provisioning first. Populate `vars/hosts.yml` and Vault-backed SNMP community variables. Confirm that the official template name in `vars/hosts.yml` matches the target Zabbix server. Set `zabbix_allow_mutations: true`.

## Run

```bash
ansible-playbook playbooks/02-provision-hosts.yml -e @vault/secrets.yml --ask-vault-pass
```

## What it does

1. Resolves the host group and official template IDs dynamically.
2. Creates or reconciles each host using `community.zabbix`.
3. Configures the SNMP interface from the host variables without logging credentials.
4. Verifies that every configured host can be retrieved afterward.

## Expected result

Each listed router is present in the selected host group with the official template linked. Run it twice in a test environment to confirm idempotency.
