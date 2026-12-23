# Inspect Custom and Built-In Triggers

## Purpose

Verifies imported custom trigger prototypes and discovered instances, then inventories enabled built-in HIGH-BANDWIDTH and LINK-DOWN triggers for later action management.

## Before you run

Run template configuration and allow time for applicable low-level discovery. The host group and custom template must already exist. This playbook is read-only when its prerequisites exist.

## Run

```bash
ansible-playbook playbooks/05-configure-triggers.yml -e @vault/secrets.yml --ask-vault-pass
```

## What it does

1. Retrieves group triggers and the custom template’s trigger prototypes.
2. Requires all three custom trigger types to exist in the template and as discovered instances.
3. Builds an in-memory catalog of custom and enabled built-in triggers.
4. Fails clearly if templates, triggers, discovery results, or enabled built-ins are missing.

## Expected result

No Zabbix trigger is created, disabled, or deleted. A failure usually indicates an incomplete template import, unmatched interface discovery, or an unavailable built-in trigger.
