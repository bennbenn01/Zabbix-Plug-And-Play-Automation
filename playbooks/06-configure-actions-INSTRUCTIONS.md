# Configure Trigger Notification Actions

## Purpose

Creates or updates up to five named Zabbix trigger actions for custom and available built-in trigger types, with problem and recovery notifications.

## Before you run

Run trigger inspection first. Set the recipient user group and media type in `vars/monitoring.yml`; both must exist uniquely in Zabbix. Set `zabbix_allow_mutations: true`.

## Run

```bash
ansible-playbook playbooks/06-configure-actions.yml -e @vault/secrets.yml --ask-vault-pass
```

## What it does

1. Rechecks trigger availability.
2. Resolves notification user-group and media-type IDs dynamically.
3. Creates or updates the three custom-trigger actions.
4. Creates or updates each built-in action only if its corresponding trigger is available and enabled.
5. Skips unavailable built-in actions with an explicit message.

## Expected result

Managed actions use the configured host group, trigger-name match, recipient group, and media type. This configures notification delivery; verify delivery with a controlled trigger test.
