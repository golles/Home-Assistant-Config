---
name: ha-validate
description: Read before you call a change to this Home Assistant configuration done, before a commit, and when CI fails on Code style or the config check.
---

# Validate a change

## Static checks

Run these from the repository root. They are the same checks as the `Code style` job in CI.

```bash
npx prettier --check .
yamllint .
```

`npx prettier --write <file>` fixes formatting. The Prettier version comes from `package-lock.json`; run `npm ci` once when `npx` cannot find it.

## Config check

```bash
./.devcontainer/scripts/check_config
```

This only works inside the dev container, where Home Assistant is installed. Outside it, say that the config check did not run and rely on CI. CI mocks `secrets.yaml` with `.github/workflows/mock-secrets-config.json`: a new `!secret` whose value must have a format (an address, a URL) needs a rule there.

## What the config check does not cover

The config check validates the schema of integrations. It does not catch:

- an entity id that does not exist or was renamed,
- a Zigbee2MQTT friendly name in an MQTT topic that does not match the device,
- a scene name such as `scene.toilet_1_helder` that Zigbee2MQTT did not create,
- an action of a custom integration, such as `ori.set_schedule`,
- Jinja that fails at runtime, or a blueprint input of the wrong type.

Cover these yourself:

1. List every entity id, MQTT topic and scene the change touches.
2. When Home Assistant MCP tools are available in the session, look each one up on the live instance. Report the ones that do not exist instead of guessing a replacement.
3. Without access to the live instance, list them for the user as "not verified".
4. Render changed templates in Developer tools > Template, or through the MCP server, with realistic values and with `unknown` and `unavailable`.

## After deployment

The automation trace is the evidence that a change works: it shows the trigger, the variables and the path through the actions. A change that touches a button, sensor or light is only verified after someone pressed or triggered it.
