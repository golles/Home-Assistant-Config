---
name: ha-add-automation
description: Read before you add or change an automation or script in this Home Assistant configuration, or when you have to decide where one belongs.
---

# Add or change an automation

## Where it goes

- It belongs to one integration or subject (aquarium, P2000, AdGuard): `packages/<subject>.yaml`, under `automation:`.
- It belongs to a room: `automations/<room>/<topic>.yaml`, for example `automations/slaapkamer/verlichting.yaml`. The folder is loaded with `!include_dir_merge_list`, so every file is a list.
- A room without a folder gets one with its Dutch name.

## Check for reuse first

- Motion that turns on a light: use `golles/motion-activated_scenes.yaml`.
- A Hue Tap dial switch: use `golles/hue_tap_dial_switch.yaml`.
- The same logic a second time: make a blueprint or script first, see `ha-blueprints`.

## Shape

```yaml
- id: toilet_light_auto
  alias: "Toilet beweging: licht bij beweging"
  description: >
    Aqara bewegingssensor (P1) op het toilet. Bij beweging gaat het licht aan.
  mode: single
  triggers:
    - trigger: state
      entity_id: binary_sensor.toilet_beweging_occupancy
      to: "on"
  actions:
    - alias: Turn on the light
      action: light.turn_on
      target:
        entity_id: light.toilet
```

- `id`: readable snake_case for a new automation. Never change an existing one.
- `alias` and `description`: Dutch, in the format from `AGENTS.md`. The description names the device and what happens.
- An `alias` on an action is English and only added when it helps to read a trace.

## Choices that matter

- `mode`: `single` drops a trigger while a run is busy, `restart` cancels the busy run, `queued` keeps every trigger. A notification about messages uses `queued`; a light with a timer uses `restart`.
- With `restart`, filter triggers in `conditions` and not in the actions: a trigger that fails the conditions does not start a run, so it cannot cancel a pending turn off.
- A state trigger with `for:` is lost when Home Assistant restarts during the wait. Something that must not be missed needs a template `binary_sensor` or the `alert:` integration.
- Read values from `trigger.to_state` instead of `states()`, so everything in one run belongs to the same event.
- Exclude `unknown` and `unavailable` with `not_from` and `not_to`, and give `float` and `int` a default.
- Notifications go to `notify.discord` with a channel from `!secret`, or to `notify.sander` for something that needs attention on a phone.

## Afterwards

Follow `ha-validate`. Check every entity id and topic against the live instance.
