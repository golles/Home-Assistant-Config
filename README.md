# My Home Assistant configurations

[![GitHub Repo stars][stars-shield]][stars]
[![License][license-shield]](LICENSE)
[![GitHub Activity][commits-shield]][commits]
[![CI Workflow][ci-workflow-shield]][ci-workflow]
[![Project Maintenance][maintenance-shield]][maintainer]
[![BuyMeCoffee][buymecoffeebadge]][buymecoffee]

## About

While trying to set up my smart home, I got a lot of inspiration from everyone sharing their Home Assistant configuration. I hope my configuration will also help you to set up your smart home.

If you find anything useful here, please star this repo.

## Project setup

I've set up my configuration with the [packages](https://www.home-assistant.io/docs/configuration/packages/) approach. The reason for this is, that I like to keep related configurations (sensors, automation's, scripts, etc) together in a single file, a package.
These [packages](packages) are usually built-in integrations or custom_components.

Everything a developer reads is in English: ids, variables, comments and blueprints. Anything that is user-facing in my home is in Dutch: aliases, descriptions and notifications. Anything that refers to a place (eg. a room) is also in Dutch.

### Automation's and scripts

Automation's that belong to a package live in that [package](packages), the others are in the [automations](automations) folder. This folder is structured on a per-room basis.
Logic that is used more than once lives in a [blueprint](blueprints).

### Custom components

Custom components, dashboard cards and themes are installed via the Home Assistant marketplace (formerly HACS), so they are not part of this repository.
There are also a few components that I've developed:

| Component                                                               | Installations                                                                                                  | Stars                                                                                                |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| [Aquatlantis Ori](https://github.com/golles/ha-aquatlantis-ori)         | ![](https://raw.githubusercontent.com/golles/ha-active-installation-badges/main/badges/ori.svg)                | ![stars](https://img.shields.io/github/stars/golles/ha-aquatlantis-ori?style=for-the-badge)          |
| [Kamstrup 403](https://github.com/golles/ha-kamstrup_403)               | ![](https://raw.githubusercontent.com/golles/ha-active-installation-badges/main/badges/kamstrup_403.svg)       | ![stars](https://img.shields.io/github/stars/golles/ha-kamstrup_403?style=for-the-badge)             |
| [Kamstrup MC66C](https://github.com/golles/Home-Assistant-Sensor-MC66C) | ![](https://raw.githubusercontent.com/golles/ha-active-installation-badges/main/badges/mc66c.svg)              | ![stars](https://img.shields.io/github/stars/golles/Home-Assistant-Sensor-MC66C?style=for-the-badge) |
| [KNMI](https://github.com/golles/ha-knmi)                               | ![](https://raw.githubusercontent.com/golles/ha-active-installation-badges/main/badges/knmi.svg)               | ![stars](https://img.shields.io/github/stars/golles/ha-knmi?style=for-the-badge)                     |
| [TomTom Travel Time](https://github.com/golles/ha-tomtom-travel-time)   | ![](https://raw.githubusercontent.com/golles/ha-active-installation-badges/main/badges/tomtom_travel_time.svg) | ![stars](https://img.shields.io/github/stars/golles/ha-tomtom-travel-time?style=for-the-badge)       |

Interested in how I track custom component installs? See my [ha-active-installation-badges](https://github.com/golles/ha-active-installation-badges) repository.

## ESPHome config

My ESPHome configuration is not part of my Home Assistant configuration.
This configuration can be found in my [ESPHome-Config](https://github.com/golles/ESPHome-Config) repository.

[buymecoffee]: https://www.buymeacoffee.com/golles
[buymecoffeebadge]: https://img.shields.io/badge/buy%20me%20a%20coffee-donate-yellow.svg?style=for-the-badge
[commits-shield]: https://img.shields.io/github/commit-activity/y/golles/Home-Assistant-Config.svg?style=for-the-badge
[commits]: https://github.com/golles/Home-Assistant-Config/commits/main
[license-shield]: https://img.shields.io/github/license/golles/Home-Assistant-Config.svg?style=for-the-badge
[maintainer]: https://github.com/golles
[maintenance-shield]: https://img.shields.io/badge/maintainer-golles-blue.svg?style=for-the-badge
[stars-shield]: https://img.shields.io/github/stars/golles/Home-Assistant-Config?style=for-the-badge
[stars]: https://github.com/golles/Home-Assistant-Config/stargazers
[ci-workflow-shield]: https://img.shields.io/github/actions/workflow/status/golles/Home-Assistant-Config/ci.yaml?style=for-the-badge
[ci-workflow]: https://github.com/golles/Home-Assistant-Config/actions/workflows/ci.yaml
