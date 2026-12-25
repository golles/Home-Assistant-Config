# TODO

Temporary list of known issues in the configuration for the new house. Remove an item when it is solved, and remove this file when the list is empty.

## Validate entities against the live instance

The config check in CI only validates the schema. Entity ids, Zigbee2MQTT friendly names in MQTT topics, scene names and Jinja templates are not checked, and that is where most mistakes end up.

- [ ] Add a check that compares every entity id in the YAML files with the entities of the live instance, for example through the Home Assistant MCP server.
- [ ] The config check has no MQTT integration, so it logs "Integration 'mqtt' does not provide trigger support" for every automation with an MQTT trigger and still exits successfully. Those automations and the Tap dial blueprint are not validated at all.
- [ ] Verify that `sensor.remote_ip` exists (`packages/network.yaml`). It is not defined in this repository.
- [ ] Verify the Ori attributes in `packages/aquarium.yaml`: the status sensor reads `light_mode`, while the alert and the button automation use `effect`.

## Aquarium monitoring

`packages/aquarium.yaml`, automation `aquarium_monitoring_alert`.

- [ ] Alert when the water temperature sensor or the Ori becomes `unavailable`. Nothing is reported today when the sensor disappears.
- [ ] Make the alerts survive a restart. The `for: 60 minutes` triggers are lost when Home Assistant restarts during the wait.
- [ ] Repeat an alert until the problem is solved. Every alert is sent once.
- [ ] Suggested approach: one template `binary_sensor` per problem (including "sensor is gone") and the `alert:` integration on top. The status is then also visible on a dashboard.
- [ ] `aquarium_airpump_temperature` runs every 30 minutes and overrules a manual choice made with the button. Decide which one wins, and add hysteresis around the 27 °C threshold.

## Blueprint for the bed light toggle

`automations/slaapkamer/verlichting.yaml` has the same "turn off, or turn on with a scene" logic four times: buttons 3 and 4 of the Tap dial switch and the two Hue Smart Buttons.

- [ ] Create a blueprint for a Hue Smart Button that toggles a light with a scene (inputs: Zigbee2MQTT name, light, scene, transition).
- [ ] Decide how the Tap dial buttons reuse the same logic: a script with `light` and `scene` fields that both the blueprint and the Tap dial buttons call.
- [ ] The three if/else blocks for the air pump and skimmer in `aquarium_buttons` can become `switch.toggle`.

## One source for day and night

"Day" is 08:00 to 00:00 in five places: four blueprint inputs and a `today_at('08:00')` template in the bedroom switch.

- [ ] Create one source, a `binary_sensor.dag` template or a schedule helper, and use it everywhere.
- [ ] The default scenes are defined twice in different units: mireds in `packages/zigbee2mqtt.yaml` and xy colours in `light_profiles.csv`. Pick one source, or document how they are kept in sync.

## Motion blueprint overrules manual changes

`blueprints/automation/golles/motion-activated_scenes.yaml`.

- [ ] Every new motion event applies the scene again, also when the light is already on. A brightness or scene chosen by hand is lost at the next motion event. Only apply the scene when the light is off or dimmed as a warning.
- [ ] When the light is turned off by hand while someone is still in the room, the next motion event turns it on again. Decide whether a manual off should block the automation for a while.

## Dial uses a stale brightness

`blueprints/automation/golles/hue_tap_dial_switch.yaml`.

- [ ] The new brightness is calculated from the state of the light in Home Assistant. When turning fast, that state lags behind the commands that were already sent, so steps get lost. Try a relative `brightness_step` per light through `mqtt.publish`, so the lamp does the calculation itself.
- [ ] Test on the dining table (eight lights) and the bedroom (four lights): turning slow and fast, turning up from off, and turning down to the minimum without the light turning off.
- [ ] Alternative to evaluate: bind the dial to the group in Zigbee2MQTT, so dimming also works when Home Assistant is down.

## Living room light when it gets dark

`automations/woonkamer/verlichting.yaml`, the automations `woonkamer_light_on_when_dark` and `woonkamer_light_off_at_night`.

- [ ] There is no illuminance sensor in the living room yet. `sensor.hue_motion_sensor_3_licht` is a placeholder: replace it in the trigger and in the condition. Until then the condition never passes and the light does not turn on.
- [ ] Verify `light.woonkamer_woonkamer` and `scene.woonkamer_woonkamer_herfstgoud` on the live instance.
- [ ] Tune the threshold of 10 lx and the times to the new sensor and its position in the room.
- [ ] Decide what happens at 23:15 when someone is still in the room: the light now always turns off.

## Aquarium schedule

`packages/aquarium.yaml`, the automation `aquarium_schedule`.

- [ ] Verify `sensor.moon_phase` on the live instance. The Moon integration is set up in the UI and the entity id depends on the language at that moment.
- [ ] The schedule buttons have an English entity id (`button.aquarium_schedule_away`, `button.aquarium_schedule_home`, `button.aquarium_schedule_home_moonlight`). Replace the old ids `button.aquarium_schema_afwezig`, `button.aquarium_schema_thuis` and `button.aquarium_schema_thuis_met_maanlicht` on dashboards.
- [ ] `full_moon` lasts about one day. Decide whether the moonlight should also run on the days around it.

## Restored from the old house, to verify

- [ ] `packages/home_modes.yaml`, automation `devices_left_on`: create the label "Uit bij afwezig" (`uit_bij_afwezig`) and give it to the lights, media players and switches that should be reported and turned off. Without labelled entities the automation does nothing. `notify.all_phones` only reaches the devices of Sander: add the phone of Myrne in `packages/notify.yaml`.
- [ ] `packages/weather_warnings.yaml`: add `meteoalarm_province` to `secrets.yaml`. Verify `binary_sensor.knmi_waarschuwing`.
- [ ] `packages/ups.yaml`: verify `sensor.ups_status` and `sensor.ups_resultaat_zelftest`. The beeper switch is left out: it used the device id of the old instance. Check whether the NUT integration now offers buttons for the beeper.
- [ ] `packages/golf75.yaml`: verify `sensor.golf_7_5_apk_expiration` (RDW) and `sensor.golf_7_5_last_known_location` (SQL sensor in the UI), add `discord_algemeen` to `secrets.yaml` and recreate the two Shortcuts automations on the phones. The picture of the car is left out: it lived in `www/`.

## Later

Parts of the old configuration (`origin/main`) that come back when there is a plan for them. See the `ha-restore-from-old-house` skill.

- [ ] Recorder: purge period and exclusions, once the instance has run for a while.
- [ ] System monitoring notifications, in a different form than before.
- [ ] Low battery notifications.
- [ ] Soundbar: check whether the package is still needed.
- [ ] Bed and alarm clock, redesigned to the current conventions.
- [ ] Master switch and alarm.
- [ ] Mechanical ventilation, new for the two Duco units.
- [ ] Maybe: Awtrix clock, Xiaomi air purifier, particulate matter sensor in the garden, count sensors.
- [ ] Blueprints for the Hue smart button, Xiaomi switch and Aqara cube, when those devices are added again.
