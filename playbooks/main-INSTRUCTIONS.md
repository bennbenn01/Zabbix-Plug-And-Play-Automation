# Run Full Deployment

## Purpose

Runs the complete Zabbix MikroTik automation workflow in dependency order by importing all seven independent playbooks.

## Before you run

Create active variable files from `vars/*.example.yml`, create and encrypt `vault/secrets.yml`, install collection requirements, and validate the target template names. Set `zabbix_allow_mutations: true` only after testing and approving the target configuration.

## Run

```bash
ansible-playbook playbooks/main.yml -e @vault/secrets.yml --ask-vault-pass
```

## Execution order

1. Provision host group.
2. Provision MikroTik hosts and official template links.
3. Import and link the custom monitoring template.
4. Aggregate item names and keys.
5. Inspect custom and built-in triggers.
6. Configure notification actions.
7. Generate the deployment verification report.

## Safety and recovery

The master playbook stops at the first failed phase. Fix the reported prerequisite or API issue, then run the failed individual playbook before rerunning the full workflow. It does not use bulk deletion or delete-missing imports.
