# home-assistant-bradford-white-connect

[![GitHub Release][releases-shield]][releases]
[![Home Assistant Marketplace][marketplace-badge]][marketplace-repository]

This custom component for Home Assistant adds support for managing your water heater via the **Bradford White Connect** platform.

> [!NOTE]
> This integration only supports accounts and water heaters that use the **Bradford White Connect** app (Ayla Networks platform). Water heaters that use the **Bradford White Wave** app (such as newer AeroTherm G2 units with built-in Wi-Fi) use a different platform and are not supported.

## What's new in 0.2.15

Version 0.2.15 expands the integration's telemetry, diagnostics, and
device controls. It also reports the appliance's live operating mode via
`current_heat_mode` and exposes `user_heat_mode` as a separate **Requested
heat mode** diagnostic sensor. The requested and actual modes can differ.

Sensor values are device-pushed telemetry. If the appliance loses power or
network connectivity, values can remain at their last reported state; the
cloud-reported `connection_status` is informational only.

## Installation instructions

### Install with Marketplace

Home Assistant 2026.11 and later include [Marketplace][marketplace]. Sign in
as an administrator, review the community warning and connect GitHub if prompted.

[![Open Bradford White Connect in Marketplace][marketplace-repository-badge]][marketplace-repository]

1. Use the button above or open **Settings → Marketplace** and search for
   **Bradford White Connect**.
2. If the repository is missing, select **Add from link**, paste
   `https://github.com/ablyler/home-assistant-bradford-white-connect` into
   **GitHub link** and select **Add**. If asked for a type, choose
   **Integration** and select **Add** again.
3. Open **Bradford White Connect**, select **Install**, review the version
   and confirm **Install**.
4. Restart Home Assistant if prompted, then [configure the integration](#configuring).

Install future releases under **Settings → Updates** and restart Home Assistant
to apply each update.

**Already using HACS?** When you upgrade to Home Assistant 2026.11 or later,
Marketplace migrates your HACS installation automatically. You can keep your
existing Bradford White Connect configuration.

### Install with HACS on older versions

If you're running a compatible Home Assistant version before 2026.11,
[install HACS][hacs-download] if needed. Search for **Bradford White Connect**
in HACS, select **Download** and restart Home Assistant. Then
[configure the integration](#configuring).

### Manual installation

1. Clone this repository.
2. Copy the `custom_components/bradford_white_connect` folder into the
   `custom_components` folder in your Home Assistant configuration directory.
3. Restart Home Assistant and [configure the integration](#configuring).

To update manually, replace the `bradford_white_connect` folder with the
copy from the latest [release][releases] and restart Home Assistant.

## Releases

Changes to the integration merged into `main` are released automatically after lint, Hassfest, HACS, and pytest validation pass. Each release increments the semantic patch version (for example, `0.2.15` to `0.2.16`) and uses the corresponding `v0.2.16` Git tag. Maintainers can also run the **Release** workflow manually from the Actions tab.

## Configuring

1. If setup didn't open automatically, use the button below or go to
   **Settings → Devices & services → Add integration** and search for
   **Bradford White Connect**.

   [![Add Bradford White Connect][add-integration-badge]][add-integration]

2. Enter your **Bradford White Connect** email address and password.
3. The integration will authenticate with the Bradford White Connect cloud API and discover the water heaters registered to your account.

## Supported entities

This custom component creates the following entities for each discovered water
heater. Entities backed by a device property are only created when the property
is actually reported by the unit, so the exact set varies by model and firmware.

| Platform        | Entity                                    | Notes                                                                                                                                      |
| --------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `water_heater`  | Controller                                | Current/target temperature, operation mode, away mode                                                                                      |
| `sensor`        | Heat pump energy usage                    | Daily kWh (heat pump)                                                                                                                      |
| `sensor`        | Resistance energy usage                   | Daily kWh (resistance element)                                                                                                             |
| `sensor`        | Daily / total energy                      | When reported by the unit                                                                                                                  |
| `sensor`        | Tank temperature (upper, lower)           | Lower only on dual-sensor units                                                                                                            |
| `sensor`        | Ambient temperature                       | Air around the appliance                                                                                                                   |
| `sensor`        | Evaporator inlet / outlet temp            | Heat pump units only (diagnostic)                                                                                                          |
| `sensor`        | Compressor discharge temp                 | Heat pump units only (diagnostic)                                                                                                          |
| `sensor`        | Evaporator superheat                      | Heat pump units only (diagnostic)                                                                                                          |
| `sensor`        | Water setpoint (current / min / max)      | Diagnostic                                                                                                                                 |
| `sensor`        | Heat pump / resistance power              | Live kW                                                                                                                                    |
| `sensor`        | Mains voltage / current                   | Diagnostic                                                                                                                                 |
| `sensor`        | Heat pump / upper / lower element current | Diagnostic                                                                                                                                 |
| `sensor`        | Wi-Fi signal strength                     | Diagnostic                                                                                                                                 |
| `sensor`        | Air filter dirtiness                      | Diagnostic                                                                                                                                 |
| `sensor`        | Appliance runtime / compressor runtime    | Total hours, diagnostic                                                                                                                    |
| `sensor`        | Mode time remaining                       | Minutes, diagnostic                                                                                                                        |
| `sensor`        | EEV position                              | Heat pump units only (diagnostic)                                                                                                          |
| `sensor`        | Hot water availability                    | Percent of stored hot water                                                                                                                |
| `sensor`        | Stored / maximum thermal capacity         | Capacity readings                                                                                                                          |
| `sensor`        | Tank size                                 | Diagnostic                                                                                                                                 |
| `sensor`        | Appliance type / model                    | Diagnostic                                                                                                                                 |
| `sensor`        | Current heat mode                         | Enum: hybrid / electric / heat_pump / high_demand / vacation                                                                               |
| `sensor`        | Requested heat mode                       | Last requested mode, diagnostic                                                                                                            |
| `sensor`        | DRM status                                | Utility load-shedding state                                                                                                                |
| `sensor`        | Active alarms                             | Set bit positions of the alarm bitmap (e.g. "bit 13 (tentative F14)"); raw bitmap + tentative descriptions in attributes — see notes below |
| `sensor`        | Connection status                         | Cloud-reported status (informational only)                                                                                                 |
| `binary_sensor` | Compressor running                        | Heat pump units only                                                                                                                       |
| `binary_sensor` | Evaporator fan running                    | Heat pump units only (diagnostic)                                                                                                          |
| `binary_sensor` | Upper / lower element running             | Electric resistance elements                                                                                                               |
| `binary_sensor` | Global error                              | Diagnostic problem indicator; `cloud_last_reported` attribute — see notes below                                                            |
| `binary_sensor` | Water overheat                            | Diagnostic problem indicator; `cloud_last_reported` attribute — see notes below                                                            |
| `button`        | Reboot controller                         | Writes `controller_reboot=1`                                                                                                               |
| `button`        | Reboot Wi-Fi                              | Writes `wifi_reboot=1`                                                                                                                     |
| `number`        | Vacation mode days                        | 1-199 days, writes `set_vacation_mode_days`                                                                                                |
| `number`        | Electric mode days                        | 1-99 days, writes `set_electric_mode_days`                                                                                                 |
| `number`        | Standard / vacation heat timer            | -1..365 days, writes `set_heat_timer_1` / `set_heat_timer_4`                                                                               |
| `switch`        | DRM advanced load-up                      | Opt-in to utility advanced load-up behavior                                                                                                |
| `switch`        | DRM service                               | Toggle DRM service acknowledgement                                                                                                         |
| `text`          | Heater name                               | Friendly name shown in the BW Connect app                                                                                                  |

### Notes on the alarm sensor and remote clear buttons

The state of the **Active alarms** sensor reports the **bit positions**
set in the raw `alarm` bitmap (e.g. `bit 13 (tentative F14)`). The raw
bitmap is preserved on the sensor's `raw_bitmap` attribute alongside
`active_bits`, `tentative_codes`, and `tentative_descriptions`.

The F-code labels and English descriptions are a **best-guess** based on
the Bradford White AeroTherm RE2H50/RE2H80 service quick-reference guide
(P/N 31-75036-1, 03-15), which covers personalities up to 86A. Newer
personalities (such as 63A on the RE2H65T10) appear to extend the fault
table with codes BW has not published publicly, and the older mapping
has been observed to disagree with field behavior on those units. Treat
the description attribute as a hypothesis, not as authoritative.

Bradford White's cloud API has no write permission for the latched
`alarm` bitmap, `global_error`, or `water_overheat_notify` outputs, so
this integration cannot clear a latched fault remotely. The **Clear alarm
counts** and **Reset filter** buttons in earlier versions did not clear
one either, and have been removed. Use the keypad Service Mode procedure
below to clear latched faults at the unit.

### Checking a fault flag that looks stuck

**Global error** and **Water overheat** show the last value the cloud
received, however old it is. Their `cloud_last_reported` attribute shows when
that was, in UTC. For any other property, check `data_updated_at` in the
[diagnostics download](#diagnostics).

An old timestamp does not mean the flag is wrong. The heater may only
report these flags when they change, so a fault that is still active could
also have an old timestamp. Before treating a flag as stale, check the
front panel and the **Active alarms** sensor. If neither shows a fault,
try the procedure below.

### How to clear a latched fault at the unit

If `Active alarms`, `Global error`, or `Water overheat` remains
asserted after the underlying problem is resolved, the latch has to be
cleared at the heater itself:

1. **Verify there is no live fault first.** Look at the front-panel
   LEDs. If a fault is actively shown (not just latched in history),
   resolve the underlying cause before clearing.
2. **Enter Service Mode.** On the front panel, press and hold the
   **UP arrow + Enter** buttons simultaneously for ~5 seconds. You'll
   hear a single beep when the buttons register, then a two-tone
   acknowledgement.
3. **Navigate to "View Faults and Counters."** Press **Mode** to cycle
   through the five Service Mode functions until the **Hybrid** LED is
   lit (that's the Faults function). The display shows the active fault
   code or `- - -` if none.
4. **Clear the fault history.** Press and hold **Enter** for ~5 seconds
   and listen for the beep. This clears all stored fault codes and
   counters on the controller.
5. **Exit Service Mode.** Press and hold the **UP + Down arrows**
   simultaneously for ~5 seconds (two beeps), or just wait 15 minutes
   for the timeout.
6. **For an actual TCO (over-temperature) trip**, the red TCO reset
   button behind the upper access panel must also be physically pressed
   before the latch will clear. The TCO opens at ~180°F and cuts power
   to its element until reset.

After the latch clears at the unit, the cloud-side output properties
will follow within one or two Bradford White Connect refresh cycles
and the HA sensors will update on the next coordinator update.

Source: Bradford White AeroTherm RE2H50/RE2H80 service quick-reference
guide (P/N 31-75036-1, 03-15). The procedure is the same on the newer
RE2H65T10 / personality 63A.

### Diagnostics

A redacted snapshot of the cloud API data — including every device property
the API returns — is available via **Settings → Devices & Services →
Bradford White Connect → Download diagnostics**. PII such as the DSN, MAC,
LAN IP, geographic coordinates, and serial number are redacted before the
file is written.

## Contributors

Thanks to [@disruptivepatternmaterial](https://github.com/disruptivepatternmaterial)
for the expanded entity coverage, diagnostics, controls, and supporting tests
merged in version 0.2.15. See [CONTRIBUTORS.md](CONTRIBUTORS.md) for the
project's contributor acknowledgements.

## Troubleshooting

If there are problems with the integration setup, advanced debug logging can be activated via the `Advanced settings` page.

Once activated, logs can be seen by:

Select `Load Full Home Assistant Log` to see all debug mode logs. Please include as much logs as possible if you open an [issue](https://github.com/ablyler/home-assistant-bradford-white-connect/issues/new?assignees=&labels=&template=issue.md).

[![Home Assistant Logs][ha-logs-badge]][ha-logs]

Debug logging can be activated without going through setup process:

[![Logging service][ha-service-badge]][ha-service]

On entry page, paste following content:

```yaml
service: logger.set_level
data:
  custom_components.bradford_white_connect: DEBUG
```

It is possible to activate debug logging on Home Assistent start. To do this, open Home Assistant's `configuration.yaml` file on your machine, and add following to `logger` configuration:

```yaml
logger:
  # Begging of lines to add
  logs:
    custom_components.bradford_white_connect: debug
  # End of lines to add
```

Home Assistant needs to be restarted after this change.

## Notice

Bradford White Connect and other names are trademarks of their respective owners.

[add-integration]: https://my.home-assistant.io/redirect/config_flow_start/?domain=bradford_white_connect
[add-integration-badge]: https://my.home-assistant.io/badges/config_flow_start.svg
[marketplace]: https://www.home-assistant.io/integrations/marketplace/
[marketplace-badge]: https://img.shields.io/badge/Home_Assistant-Marketplace-blue.svg?style=flat
[marketplace-repository]: https://my.home-assistant.io/redirect/marketplace_repository/?owner=ablyler&repository=home-assistant-bradford-white-connect&category=integration
[marketplace-repository-badge]: https://my.home-assistant.io/badges/marketplace_repository.svg
[hacs-download]: https://www.hacs.xyz/docs/use/download/download/
[ha-logs]: https://my.home-assistant.io/redirect/logs
[ha-logs-badge]: https://my.home-assistant.io/badges/logs.svg
[ha-service]: https://my.home-assistant.io/redirect/developer_call_service/?service=logger.set_level
[ha-service-badge]: https://my.home-assistant.io/badges/developer_call_service.svg
[releases-shield]: https://img.shields.io/github/release/ablyler/home-assistant-bradford-white-connect.svg?style=flat
[releases]: https://github.com/ablyler/home-assistant-bradford-white-connect/releases
