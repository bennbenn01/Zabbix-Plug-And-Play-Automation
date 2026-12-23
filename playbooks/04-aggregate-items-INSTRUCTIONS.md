# Aggregate Item Names and Keys

## Purpose

Read-only export of all items associated with hosts in the configured group. It returns only the requested `name` and `key_` fields.

## Before you run

The target group and hosts must already exist. This playbook does not need `zabbix_allow_mutations: true`.

## Run

```bash
ansible-playbook playbooks/04-aggregate-items.yml -e @vault/secrets.yml --ask-vault-pass
```

## What it does

1. Resolves the actual host-group ID.
2. Calls `item.get` with only `name` and `key_`, sorted by name.
3. Writes JSON and CSV reports with restrictive `0600` permissions.
4. Prints the API record count.

## Output

- `reports/items/aggregated-items.json`
- `reports/items/aggregated-items.csv`

Identical rows are retained because the requested output intentionally excludes host identity.
