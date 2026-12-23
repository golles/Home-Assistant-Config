---
name: ha-zigbee2mqtt
description: Read when a change involves Zigbee buttons, dials, motion sensors, light groups, Zigbee scenes or MQTT topics under zigbee2mqtt/, or when a Zigbee command fails with BUSY or NOT_FOUND.
---

# Zigbee2MQTT in this configuration

## Friendly names are part of the contract

Buttons are read from MQTT, not through device triggers, because a device id means nothing to a reader. The topic contains the friendly name from Zigbee2MQTT, including capitals and spaces:

```yaml
triggers:
  - trigger: mqtt
    topic: zigbee2mqtt/Toilet schakelaar/action
    payload: left_press
```

Renaming a device in Zigbee2MQTT breaks every automation that uses its topic, without an error. Search the repository for the old name before a rename.

## Topics

- `zigbee2mqtt/<name>/action`: the action as plain text. Use this for buttons.
- `zigbee2mqtt/<name>`: the full JSON payload. Use this when you need more than the action, such as `action_step_size` of a dial. Filter on the action in `conditions`, because this topic also carries battery and link quality updates.
- `zigbee2mqtt/<name>/set`: commands to a device or group.

## Known payloads

| Device                 | Actions                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------- |
| Hue Smart Button       | `on`, `off` (alternating: treat both as a toggle)                                  |
| Hue wall switch module | `left_press`                                                                       |
| Hue dimmer switch      | `on_press`, `off_press`, `up_press`, `down_press`                                  |
| Hue Tap dial switch    | `button_1_press` to `button_4_press`, `brightness_step_up`, `brightness_step_down` |

Look up the payloads of a new device type in the Zigbee2MQTT device page, or read them from the live MQTT traffic, and add them here.

## Groups and BUSY

A command to a Zigbee group is a broadcast. The coordinator refuses broadcasts that follow each other too quickly and answers BUSY.

- Send rapid commands (dimming with a dial) to the member lights, not to the group.
- Wait about 4 seconds between configuration commands to a group; 0.5 seconds is enough for a single device.
- Only the group is exposed to HomeKit, not the members.

## Default scenes

The script `script.zigbee_lampen_instellen` in `packages/zigbee2mqtt.yaml` is the source of the default scenes (Helder, Gedimd, Nachtlampje, Rust, Ontspannen, Lezen, Concentreren, Energie).

- A device or group gets the scenes when it has the label `Standaard scenes` in Home Assistant.
- Zigbee2MQTT creates the entity `scene.<device>_<ID>_<name>`, for example `scene.toilet_1_helder`. Automations refer to these entities.
- Lights without colour temperature only get the scenes marked `brightness_only`.
- The script is idempotent: run it after adding a light or changing the list. It removes scenes that are no longer in the list.
- `light_profiles.csv` holds the same set as light profiles; keep both in sync when a scene changes.
