# wakepsx-on-bt

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![HA Custom Component](https://img.shields.io/badge/Home%20Assistant-Custom%20Component-blue?style=for-the-badge&logo=homeassistant)](custom_components/wakepsx_on_bt/)
[![ESPHome](https://img.shields.io/badge/ESPHome-Firmware-blue?style=for-the-badge&logo=esphome)](esphome/)

Wake up your PlayStation (PS3, PS4, PS5) from Home Assistant over Bluetooth.

This repository contains two components that work together:

| Component | Description | Documentation |
|---|---|---|
| **HA Custom Component** | Home Assistant integration — button entity, config flow, wake logic | [custom_components/wakepsx_on_bt/](custom_components/wakepsx_on_bt/README.md) |
| **ESPHome Firmware** | ESP32 gateway for reliable Bluetooth wake (recommended method) | [esphome/](esphome/README.md) |

The integration relies on **[pywakepsx-on-bt](https://github.com/FreeTHX/pywakepsx-on-bt)** — a standalone Python library that handles HCI-level Bluetooth operations and MAC address extraction from USB controllers.

## Quick start

<!-- ha-marketplace:exclude-start -->
### Installation

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=FreeTHX&repository=wakepsx-on-bt&category=integration)

Or manually: copy `custom_components/wakepsx_on_bt/` into your HA `config/custom_components/` directory and restart Home Assistant.
<!-- ha-marketplace:exclude-end -->

### Configuration

Go to **Settings → Devices & Services → Add Integration → Wake PSX on Bluetooth** and connect your controller via USB when prompted.

For the ESPHome method, flash the firmware first: see [esphome/README.md](esphome/README.md).

## License

[MIT License](LICENSE)
