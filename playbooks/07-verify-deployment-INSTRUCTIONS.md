# Verify Deployment

## Purpose

Collects observed Zabbix API state and writes a deployment-verification report. It does not mark unexecuted or missing checks as successful.

## Before you run

Run aggregation, template configuration, trigger inspection, and action configuration first. The aggregation reports must exist. This playbook is read-only when prerequisites exist.

## Run

```bash
ansible-playbook playbooks/07-verify-deployment.yml -e @vault/secrets.yml --ask-vault-pass
```

## What it does

1. Inspects the host group, custom trigger prototypes, and discovered triggers.
2. Retrieves hosts, interfaces, parent-template links, and managed actions.
3. Checks that aggregation reports are present.
4. Writes actual observed results rather than planned state.

## Output

`reports/verification/deployment-verification.json`

Review this report and perform a controlled notification test before considering alerting operational.
