---
name: ha-restore-from-old-house
description: Read when the user wants to bring back a package, automation, blueprint, dashboard or script from the configuration of the old house, or asks how something used to work.
---

# Restore something from the old house

The configuration was started from scratch for the new house. The old configuration is not migrated: parts come back one at a time, adapted to the new hardware. Remove this skill when nothing is left to bring back.

## Where the old configuration is

The last commit of the old configuration is `23deced`.

```bash
git ls-tree -r --name-only 23deced               # everything that existed
git show 23deced:packages/alarm.yaml             # one file
git grep -n "vacation_mode" 23deced -- packages  # search the old configuration
```

Read the old file from git. Do not check it out over the working tree.

## Steps

1. Read the old file and list every entity, device, secret, custom integration, script and template it depends on.
2. Ask which of those exist in the new house. Devices have new names: Zigbee devices are named after the room, and entities of the Ori are prefixed with `woonkamer_`. Never guess a new entity id; check the live instance or ask.
3. Leave out what does not exist. Do not keep it as commented code.
4. Rewrite to the current conventions in `AGENTS.md`: current syntax, Dutch alias and description, English comments.
5. Replace device triggers with MQTT triggers, see `ha-zigbee2mqtt`.
6. Dependencies that were removed with the old configuration (`custom_templates/`, `scripts.yaml`, `custom_scripts/`) are restored only as far as the part needs them.
7. Restore one subject per commit, and say in the commit message what was left out and why.

## What does not come back

- `lovelace/` dashboards in YAML and the `www/` resources: dashboards are managed in the UI.
- `custom_components/`, themes and the resource tooling: these are installed through the marketplace.
