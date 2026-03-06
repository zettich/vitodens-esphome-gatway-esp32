# Vitodens 100 OpenTherm Gateway (ESPHome + ESP32)

ESPHome firmware for controlling a **Viessmann Vitodens 100-W** gas condensing boiler via OpenTherm, designed for use with Home Assistant.

## Hardware

| Component | Details |
|---|---|
| Microcontroller | Wemos D1 Mini32 (ESP32) |
| OpenTherm adapter | [DIYLESS Master OpenTherm Shield](https://diyless.com/product/master-opentherm-shield) |
| OT bus pins | GPIO 21 (in), GPIO 22 (out) |
| Boiler | Viessmann Vitodens 100-W |

> **Note:** This firmware acts as an OpenTherm **master** (thermostat). Your existing thermostat must be disconnected — only one master can be on the OT bus.

## Features

### Boiler control

- CH (Central Heating) enable/disable with adjustable flow setpoint (25–70 °C)
- DHW (Domestic Hot Water) enable/disable with adjustable setpoint (10–60 °C)
- Max CH flow setpoint and max relative modulation level

### Telemetry

| Sensor | Unit | Notes |
|---|---|---|
| CH Flow Temperature | °C | Supply water temp |
| Return Water Temperature | °C | For delta-T monitoring |
| DHW Temperature | °C | Hot water temp |
| Outdoor Temperature (OT) | °C | From boiler's sensor, with range filter |
| System Water Pressure | bar | CH circuit pressure |
| Burner Modulation Level | % | With corrupt-data filter |
| Exhaust Gas Temperature | °C | Flue gas temp |
| Fan Speed / Setpoint | rpm | Combustion fan |
| CH/DHW Reported Setpoints | °C | What the boiler actually received |
| Gateway WiFi RSSI | dBm | Signal strength |
| Gateway Uptime | s | Time since last reboot |

### Binary sensors

- CH Heating Active, DHW Heating Active, Burner Flame On
- Fault flags: General Fault, Low Water Pressure, Flame Failure, Air Pressure, Water Overtemperature
- Diagnostic Indication, Service Required, DHW Circuit Present

### Resilience

**WiFi recovery after power outage:**

The ESP32 boots faster than typical WiFi infrastructure (PoE router, UniFi APs). If WiFi isn't available yet, the device enters fallback AP mode and automatically reboots after 5 minutes to retry. No `captive_portal` — it blocks auto-recovery.

```
Boot → try WiFi (90s) → fallback AP → 300s timeout → reboot → retry → connect
```

Key settings:
- `fast_connect: true` — skips AP scanning, saves ~5–10s per attempt
- `power_save_mode: none` — keeps WiFi radio always on for stability
- `reboot_timeout: 300s` — auto-reboot if no WiFi for 5 minutes

**Failsafe when Home Assistant is down:**

On every boot, the firmware immediately activates a safe heating profile **before** WiFi or HA connects:

- CH flow setpoint = 50 °C, CH enabled
- DHW setpoint = 55 °C, DHW enabled
- Max CH flow setpoint = 75 °C

When HA connects, the automation **"Boiler – Restore on HA start"** overrides these with the proper values.

A 300-second interval acts as a safety net: if HA disconnects during normal operation, the failsafe profile is re-applied within 5 minutes.

`api: reboot_timeout: 0s` prevents the ESP from rebooting when HA is unreachable — the failsafe keeps the boiler running safely instead.

### Remote restart

A **Gateway Restart** button is available in Home Assistant for rebooting the ESP without physical access to the boiler room.

## Setup

1. Clone this repository:

```bash
git clone https://github.com/zettich/vitodens-esphome-gatway-esp32.git
cd vitodens-esphome-gatway-esp32
```

2. Create a `secrets.yaml` file (not committed):

```yaml
wifi_ssid: "Your WiFi SSID"
wifi_password: "your-wifi-password"
fallback_ap_password: "fallback-password"
ota_password: ""
```

3. Flash:

```bash
# First flash (via USB):
esphome run vitodens_opentherm.yaml

# Subsequent updates (OTA, replace with your device IP):
esphome run --device 10.x.x.x vitodens_opentherm.yaml
```

## Vitodens 100 OpenTherm compatibility notes

The following OpenTherm data IDs are **not supported** by Vitodens 100-W:

- OEM fault code (ID 5)
- DHW flow rate (ID 19)
- Flame current (ID 35)
- Lifetime counters: burner starts/hours, CH pump starts/hours, DHW pump starts/hours (IDs 116–123)

These values are available through the ViCare cloud integration instead.

## Home Assistant automation

You'll need a HA automation to restore proper boiler settings after HA restarts. Example trigger:

```yaml
automation:
  - alias: "Boiler – Restore on HA start"
    trigger:
      - platform: homeassistant
        event: start
    action:
      # Set your desired CH/DHW setpoints and enable/disable switches here
```

## License

MIT
