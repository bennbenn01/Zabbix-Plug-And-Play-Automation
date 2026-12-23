# Provision Host Group

## Purpose

Creates the configured Zabbix host group only when it is absent, then retrieves and records its actual group ID. It never uses a hard-coded ID.

## Before you run

Create `vars/zabbix.yml`, `vars/hosts.yml`, and `vars/monitoring.yml` from their `.example.yml` counterparts. Create and encrypt `vault/secrets.yml`. Set `zabbix_allow_mutations: true` to permit creation.

## Run

```bash
ansible-playbook playbooks/01-provision-hostgroup.yml -e @vault/secrets.yml --ask-vault-pass
```

## What it does

1. Validates API transport, port, and Vault-supplied token settings.
2. Retrieves the requested group by name.
3. Creates it through `community.zabbix` when missing, or uses the JSON-RPC fallback when configured.
4. Reports the resolved group ID.

## Expected result

The configured group exists exactly once. A repeat run reports the existing group without creating a duplicate.
