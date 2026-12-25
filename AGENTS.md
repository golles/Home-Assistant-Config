# AGENTS.md

## Repository contract

This repository is the configuration of a real home. A change that reaches the live instance switches real lights, sends real notifications and controls an aquarium with living animals. Prefer small, reviewable changes.

Keep these invariants in mind for every task:

- Entity ids, Zigbee2MQTT friendly names (they are part of MQTT topics) and scene names are an API. Nothing in CI checks that they exist, so never invent one: look it up on the live instance or ask.
- The `id` of an automation is its identity in the entity registry. Never change the `id` of an existing automation: the old entity stays behind and the new one gets a `_2` suffix.
- This repository is public. Never commit `secrets.yaml`, tokens, addresses, coordinates or hostnames. Use `!secret` and add a matching rule to `.github/workflows/mock-secrets-config.json` when the default mock value does not fit the schema.
- `custom_components/`, `themes/` and `www/` are installed through the marketplace on the live instance and are not part of this repository. `.storage/` is never read or edited.
- Never commit or push with a work identity. The `ha-change-control` skill explains how to check.

## Repository essentials

- `configuration.yaml` only loads packages, automations, scripts and scenes. Integrations that support it are configured in the UI.
- `packages/` holds everything that belongs to one integration or subject (sensors, scripts and automations together), one file per subject.
- `automations/<room>/` holds automations that belong to a room and not to a package. Rooms have Dutch names.
- `blueprints/automation/golles/` holds our own blueprints. The `homeassistant/` blueprint folders are shipped by Home Assistant: do not edit them.
- `TODO.md` is the temporary list of known issues.

## Conventions

- Language: everything a developer reads is English (ids, variables, comments, blueprints, commit messages, documentation). Everything a resident sees is Dutch (aliases, descriptions, notification texts, names of scenes, rooms and devices).
- Entity ids: an entity that comes from a device keeps the Dutch id it gets from the device and room name, for example `light.woonkamer_aquarium_licht`. A helper or template entity we define ourselves gets an English entity id and a Dutch name, for example `input_boolean.vacation_mode` named "Vakantiemodus". Give a template entity a `unique_id` and a `default_entity_id`, otherwise the id is derived from the Dutch name.
- Alias: `"<Plek of onderwerp>: <wat het doet>"`, lower case after the colon, for example `"Kledingkast: licht bij beweging"`. Notifications use `"Notificatie: <onderwerp>"`.
- Every automation has a Dutch `description` that says which device triggers it and what happens.
- A new automation gets a readable snake_case `id`, for example `toilet_light_auto`. Existing UUID ids stay as they are.
- Use the current syntax: `triggers`, `conditions`, `actions`, `trigger:` and `action:`. Leave out empty keys such as `conditions: []`.
- Comments explain why, not what, and describe the current state.
- Logic that is needed twice becomes a blueprint or a script.
- Format with Prettier (2 spaces, 80 columns for prose). Jinja templates may be longer than 80 columns.

## Required guidance by task

Read the matching skill in `.claude/skills/` before acting.

| Task                                                            | Skill                       |
| --------------------------------------------------------------- | --------------------------- |
| Check a change before it is committed                           | `ha-validate`               |
| Add or change an automation or script                           | `ha-add-automation`         |
| Buttons, dials, groups, scenes or MQTT topics of Zigbee devices | `ha-zigbee2mqtt`            |
| Write or change a blueprint                                     | `ha-blueprints`             |
| Bring something back from the configuration of the old house    | `ha-restore-from-old-house` |
| Branch, commit, pull request, git identity                      | `ha-change-control`         |

Skill descriptions say when to use a skill, not what it explains. Skills and documentation describe the current state and are never logs: rewrite outdated guidance instead of appending history. The configuration files stay authoritative when guidance has drifted.

## Validation commands

```bash
npx prettier --check .
yamllint .
./.devcontainer/scripts/check_config   # inside the dev container only
```

The config check validates the schema, nothing more. The `ha-validate` skill describes what it misses and how to cover that.
