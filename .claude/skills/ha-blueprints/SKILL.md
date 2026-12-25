---
name: ha-blueprints
description: Read before you write or change a blueprint under blueprints/automation/golles/, or when the same automation logic is about to be written a second time.
---

# Blueprints

## When

Logic that is needed twice becomes a blueprint. Logic that several automations call with different arguments, and that has no trigger of its own, becomes a script with `fields`.

Only files under `blueprints/automation/golles/` are ours. The `homeassistant/` folders are shipped by Home Assistant and are overwritten by it.

## Conventions

- Blueprints are English, including input names and descriptions: they are published for other people through `source_url`. The automation that uses a blueprint has a Dutch alias and description.
- `author: golles`, and a `source_url` that points at the file on `main`.
- Group inputs into sections (`name`, `icon`, `input`) and collapse optional sections with `collapsed: true`.
- Give every optional input a `default`. Use `""` for an optional entity and `[]` for optional actions or lists, and handle that default in the templates.
- Use the narrowest selector: filter entities on `domain` and `device_class`.
- Changing or removing an input key breaks every automation that uses the blueprint. Search `automations/` and `packages/` for the blueprint path first.

## Templates

- An `!input` cannot be used inside a template. Assign it to a variable first.
- Triggers can only use `trigger_variables`, and those accept limited templates: no `states()` in the variable itself. Reading state inside the trigger's own `value_template` is fine.
- An entity input with `multiple: true` can still arrive as a single string from YAML. Normalise it: `{{ [x] if x is string else x }}`.

## Run mode

- A light with a timer uses `mode: restart`, so new motion cancels the pending turn off.
- Put the filtering of triggers in `conditions`. A trigger that does not pass the conditions never starts a run and therefore never cancels one.
- A `wait_for_trigger` with a template only continues when the template changes from false to true. It waits forever when the template is already true at that moment.
- Check the state again after a wait: the light may have been turned off by hand in the meantime.

## Testing

A blueprint cannot be tested in CI beyond its schema. After a change, reload automations and trigger every automation that uses the blueprint, then read the trace. `TODO.md` lists the known open issues of the existing blueprints.
