# Mopeka Pro

<!-- ha-marketplace:exclude-start -->
[![Test](https://github.com/trooperthorn/ha_int_mopeka/actions/workflows/test.yml/badge.svg)](https://github.com/trooperthorn/ha_int_mopeka/actions/workflows/test.yml) [![Validate](https://github.com/trooperthorn/ha_int_mopeka/actions/workflows/validate.yml/badge.svg)](https://github.com/trooperthorn/ha_int_mopeka/actions/workflows/validate.yml)
<!-- ha-marketplace:exclude-end -->

Mopeka Pro is a fork of [Mopeka Enhanced](https://github.com/bb12489/mopeka-enhanced) (`bb12489/mopeka-enhanced`, forked at release v0.4.4) for Mopeka Bluetooth tank sensors. It keeps upstream's tank presets, guided setup, and fill and remaining-volume sensors, and changes how the code is delivered: it runs under its own domain, `mopeka_pro`, next to Home Assistant's core `mopeka` integration instead of replacing it, and it ties its one Python dependency to the version core installs.

Home Assistant 2026.12.0 or newer is required.

## Why this fork exists

### Custom integration code runs inside the trust boundary

A custom integration is Python imported into the Home Assistant process. It runs with the same rights as core itself: it can read every other integration's tokens and passwords in `.storage`, call any service, and open network connections. Installing one is a decision to trust whoever can publish to its repository, every time a new release is installed. This fork moves that decision to a repository Sean controls, so code reaches the Home Assistant process only after a reviewed merge here, and an upstream release changes nothing until it is deliberately pulled in.

Upstream Mopeka Enhanced also registers itself as `mopeka`, the domain of a core integration. A custom integration with a core domain wins, so installing it replaces core code that Home Assistant would otherwise load from its own release. A compromised or broken upstream release would therefore take over a domain users think of as core.

### A single-maintainer upstream that moves fast

Upstream has one maintainer, describes itself as under active, heavy development, and says it was built with AI coding assistance. None of that is a defect, and the code works, but it means releases arrive often and are reviewed by one person. Its manifest also declared `mopeka-iot-ble>=0.8.0`, a floor that predates the library release core now ships, and tested against 0.8.0. Pulling upstream changes into this fork through a reviewed merge, and testing against the exact library version core installs, gives each change a second reader before it runs.

### Coexistence with core instead of replacement

Because upstream shadows `mopeka`, there is no way to run it and core side by side, compare them on the same sensor, or remove it without that removal also changing what the `mopeka` domain means. Under `mopeka_pro`, core `mopeka` stays core, this integration is an addition, and removing it is an ordinary uninstall.

## What the fork changes, and what it does not

| Area | Upstream v0.4.4 | This fork |
| --- | --- | --- |
| Domain and folder | `mopeka`, `custom_components/mopeka` | `mopeka_pro`, `custom_components/mopeka_pro` |
| Name | Mopeka | Mopeka Pro |
| `mopeka-iot-ble` | `>=0.8.0`, tested against 0.8.0 | `>=1.0.0`, a floor at core 2026.12.0's own pin, tested against exactly 1.0.0 |
| Pro-200B compatibility shim | `_mopeka_iot_ble_compat.py` patched device type `0x12` into the library at import | Removed. `mopeka-iot-ble` 1.0.0 ships that exact table entry, and the shim mutated a module core's `mopeka` also imports. A test proves the pinned library supports `0x12` |
| Version | `0.4.4` | Calendar based, `YYYY.MM.DD.N` |
| `hacs.json` minimum | 2026.10.0 | 2026.12.0, the release whose library pin this fork matches |
| Manifest | | `codeowners`, `documentation`, and `issue_tracker` point here; `categories: ["energy"]` and `connectivity: ["bluetooth"]` added, matching core |
| CI | hassfest, HACS, ruff, mypy, both test suites on the community harness | The same checks with every action pinned by commit, on `pytest-homeassistant` 2026.12.0, plus asserts that the installed core, harness, and library versions equal the test pins and that the manifest floor equals core's pin |

Unchanged: the Bluetooth matchers, every tank preset, the sensor math, the config, reconfigure, and options flows, the translations, and the config entry data keys.

## Coexistence with core `mopeka`

### Core will also discover the sensor: ignore it

This manifest keeps upstream's Bluetooth matchers, which are identical to core's (manufacturer ID 89, service UUID `0000fee5-0000-1000-8000-00805f9b34fb`, the same ten `manufacturer_data_start` values). Home Assistant's Bluetooth manager starts one discovery flow for every domain whose matcher fits an advertisement (`homeassistant/components/bluetooth/manager.py`, verified at tag 2026.12.0). Every Mopeka sensor in range therefore produces two discoveries: one for Mopeka Pro and one for core Mopeka.

Set the sensor up under Mopeka Pro, and choose **Ignore** on the core Mopeka discovery. Ignoring stores an ignored entry in the `mopeka` domain for that sensor's Bluetooth address, so core stops offering it. To undo it later, open **Settings > Devices & services**, filter for ignored integrations, and select **Stop ignoring**.

Configuring the same sensor under both integrations is possible, because both only listen to broadcast advertisements and neither connects to the sensor, but it creates two sets of entities for one tank. This has not been tested.

### Both integrations share one Python environment, so this one follows core's version

Home Assistant installs every integration's requirements into the same Python environment. It processes core `mopeka`'s requirement whenever it loads that integration's config flow, which includes every core discovery flow, even one that ends up aborted because the sensor is ignored (`_load_integration` in `homeassistant/config_entries.py` calls `async_process_deps_reqs` before the flow runs; verified at tag 2026.12.0). Two integrations that named different exact versions would each ask for their own version whenever they loaded.

The manifest therefore declares `mopeka-iot-ble>=1.0.0`: a floor at the version core pins, so the library core installs always satisfies it, and this integration never asks pip for a different one. An exact `==1.0.0` was the first choice and is what CI tests against, but hassfest rejects it. Its custom-integration requirements check (`script/hassfest/requirements.py`, verified at tag 2026.12.0) refuses an exact pin of any package core depends on, because that pin starts a version fight the day core bumps the package, and suggests exactly this floor instead.

Facts behind the requirement, verified on 2026-12-06:

- Core 2026.12.0 pins `mopeka-iot-ble==1.0.0` in `homeassistant/components/mopeka/manifest.json` at tag `2026.12.0`.
- `mopeka-iot-ble` does not appear in that release's `homeassistant/package_constraints.txt`.
- `mopeka-iot-ble` 1.0.0 lists device type `0x12` (Pro-200B) in `mopeka_iot_ble.parser.DEVICE_TYPES`.
- hassfest at that tag fails `mopeka-iot-ble==1.0.0` in a custom manifest with "pins a package Home Assistant depends on" and accepts `>=1.0.0`.

Not verified:

- Whether every Home Assistant installation already has `mopeka-iot-ble` installed before either integration loads. If it were missing, pip would resolve `>=1.0.0` on its own, and because the package is not in core's constraint file it could pick a newer release than core pins. Core's own `mopeka` installs `==1.0.0` the moment it runs any discovery flow, which in practice happens as soon as a Mopeka sensor is in range.
- What pip does on a running Home Assistant OS install if two integrations ever named conflicting versions. The reasoning above predicts they would replace each other's version; it has not been observed.

When a core release moves its pin, this fork moves the floor, `requirements-dev.txt`, `hacs.json`, and the version literals in `.github/workflows/test.yml` in one change, after the tests pass against the new library. Dependabot is configured to ignore `mopeka-iot-ble` so it never proposes a version core has not adopted.

## Migrating from Mopeka Enhanced (domain `mopeka`)

The new integration has a different domain, so Home Assistant treats it as a new integration with new config entries and new entities. Nothing carries over automatically. Each step below says what it changes. Take a backup first.

1. **Inventory before changing anything.** Write down the entity IDs of the current Mopeka sensors (for example `sensor.<tank>_tank_fill`, `sensor.<tank>_tank_level`, `sensor.<tank>_volume_remaining`) and every automation, script, and dashboard that uses them. Open the device's **Configure** dialog and note the medium, tank preset or custom height, capacity and unit, top-mount setting, and sensor mount height. Changes nothing.
2. **Install Mopeka Pro and set the sensor up again.** Install this repository (see Installation), restart, and add the sensor under **Mopeka Pro** with the same settings. Its entities get new entity IDs, with a `_2` suffix where the old IDs are still taken. Both integrations now report the same tank. Changes nothing that existing automations use.
3. **Remove the old entry, then the old integration.** Delete the Mopeka Enhanced config entry for the sensor (its entities go with it, so anything still pointing at the old IDs stops updating until step 4). Then remove Mopeka Enhanced in HACS or the Marketplace and restart. This last part matters: until `custom_components/mopeka` is gone, upstream's code still loads in-process for discovery flows. After the restart core `mopeka` is back in charge of its domain and offers a discovery for the sensor; choose **Ignore**.
4. **Rename the new entities to the old IDs.** In **Settings > Entities**, change each Mopeka Pro entity's ID to the ID it replaces. Automations, scripts, and dashboards that use those IDs work again without edits. The recorder keys history and long-term statistics by entity ID, so the graphs should continue across the switch; this has not been verified on a live install.

Rolling back is the same procedure in reverse: delete the Mopeka Pro entry, stop ignoring the core discovery or reinstall Mopeka Enhanced, and rename entities back.

## Features

- **Propane and LPG tank presets**: vertical and horizontal tanks across North America, Europe, South Africa, New Zealand, Latin America, Israel, South Korea, the Philippines, and Bangladesh, plus Flame King and ASME tanks.
- **IBC tote presets**: 275 gal and 330 gal for non-propane media, including water and diesel.
- **Custom tanks**: enter usable fill height in millimeters and capacity. Custom propane tanks support gallons or kilograms; other media support gallons or liters.
- **Top-mount support**: TD40, TD200, and Pro-200B are detected automatically. Other sensors can use a manual top-mount override when they measure the air gap above the liquid. A separate sensor mount height accounts for headspace above the full-tank level.
- **Guided setup**: Bluetooth discovery and manual device selection, plus reconfigure and options flows that adapt to the medium and sensor mounting position.
- **Horizontal preset calculations**: circular-segment math converts liquid height into fill percentage for horizontal cylindrical presets.
- **Tank sensors**: raw level, fill percentage, and remaining volume in gallons, kilograms, or liters according to the selected preset or custom capacity.
- **Diagnostics and empty-tank handling**: medium and preset labels, battery, reading quality, and other device diagnostics. Low reading quality near empty latches the calculated fill at 0% until readings recover.

## A word on tank presets

Non-ASME regional tank dimensions come from the `tank_types.js` file extracted from the Mopeka tank app by the upstream maintainer: [mopeka-tank-types](https://github.com/bb12489/mopeka-tank-types). Some regions share tank geometry and use an existing matching preset. The Colombian horizontal 500 gal entry is excluded because its source diameter of 9000 mm needs verification.

ASME horizontal tank presets are sourced from manufacturer spec sheets; upstream lists the sources on its [wiki](https://github.com/bb12489/mopeka-enhanced/wiki#supported-horizontal-propane-tanks--sources).

## Screenshots

These are upstream's screenshots. The integration is named Mopeka Pro here, and everything else on screen is unchanged.

### Setup and mounting position

<img src="images/screenshots/setup_medium.png" alt="Medium type and manual top-mount option" width="75%" />

### Propane presets

<img src="images/screenshots/propane_presets_current.png" alt="Propane tank preset selector" width="75%" />

### Sensors

<img src="images/screenshots/sensors_current.png" alt="Tank fill, remaining volume, and diagnostic sensors" width="75%" />

## Horizontal tank geometry

For a horizontal cylinder, the same change in liquid height represents different amounts of liquid near the bottom and near the middle. Horizontal **presets** use a circular-segment calculation to account for that changing cross-section.

The calculation uses the preset tank's diameter and a fixed empty-reading offset, then applies its rated capacity to report the amount remaining. It models a cylindrical cross-section; it does not separately model rounded endcaps. Custom tanks use a **linear** height-to-fill calculation, even when the entered height is a horizontal tank's diameter. See `custom_components/mopeka_pro/sensor.py` for the implementation.

## Top-mount sensors (TD40, TD200, Pro-200B)

Top-mount sensors measure the **air gap** from the sensor down to the liquid surface, rather than liquid height from the tank bottom. TD40, TD200, and Pro-200B devices are detected automatically and stay locked to AIR. For other sensors mounted at the top, enable the manual top-mount option during setup, reconfigure, or the options flow. You can turn that manual option off later through reconfigure or options.

Two heights determine the calculated fill:

- **Max Water Level Height**: the fill height at 100% full, measured from the tank bottom. Enter it for a custom tank; an IBC preset supplies it automatically.
- **Sensor mount height** (the Mopeka app's "Overall Height"): the height of the sensor's own mounting point above the tank bottom. Leave it at 0 if the sensor sits flush with the max-fill line (the default). If the sensor sits above the max-fill line (headspace, a vent, a raised fitting), set the true mounting height here so the tank can reach 100% instead of maxing out early.

For a custom tank, both heights can be set during initial setup, reconfigure, or the options flow. With an IBC preset, the maximum fill height is fixed and you enter only the sensor mount height.

## Installation

<!-- ha-marketplace:exclude-start -->
[![Open this repository in the Marketplace or HACS on your Home Assistant instance.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=trooperthorn&repository=ha_int_mopeka&category=integration)

To add it by hand, go to **Settings > Marketplace**, select **Add from link**, enter `https://github.com/trooperthorn/ha_int_mopeka`, and select **Add**. With HACS, open **HACS > Integrations > three-dot menu > Custom repositories** and add the same URL as an `Integration`.
<!-- ha-marketplace:exclude-end -->

Install **Mopeka Pro**, restart Home Assistant, then add the sensor from **Settings > Devices & services**. If you are coming from Mopeka Enhanced, follow the migration section above instead.

A tank size is not set automatically. Choose a preset or a custom height to enable the fill percentage sensor, and enter a custom capacity greater than zero to enable remaining volume for a custom tank.

## Releases

HACS and the Marketplace install from GitHub Releases, and the manifest `version` must equal the release tag without its `v` prefix. Until this fork moves to the merge-to-main release automation its other integrations use, a release is cut by hand: set the manifest version, add the matching `## [YYYY.MM.DD.N]` section to `CHANGELOG.md`, merge, and push a `vYYYY.MM.DD.N` tag on that commit. Upstream's `release.yml` then publishes the GitHub Release with the changelog section as its notes.

## Development

The integration code lives in `custom_components/mopeka_pro`. Use Python 3.14.2 or newer and install the exact pins:

```sh
python -m pip install -r requirements-dev.txt
python -m ruff check custom_components tests tests_integration
python -m ruff format --check custom_components tests tests_integration
python -m mypy
python -m pytest -p no:pytest_homeassistant -q tests
python -m pytest -q tests_integration
```

The two suites run in separate pytest processes. `tests/` replaces `homeassistant.*` in `sys.modules` with lightweight stubs, so it disables the harness plugin and runs anywhere, Windows included. `tests_integration/` runs against real Home Assistant through `pytest-homeassistant`, which imports `fcntl`, so on Windows it runs under WSL or Linux. `agent.md` is the contract for AI-assisted changes in this repository.

## Credits

Mopeka Enhanced is the work of [@bb12489](https://github.com/bb12489), whose README credits real-world comparison against the Mopeka app on a 40 lb vertical propane tank, a 100 lb horizontal propane tank, and a 330 gal IBC tote. It builds on Home Assistant core's Mopeka integration by [@bdraco](https://github.com/bdraco), and on [`mopeka-iot-ble`](https://github.com/Bluetooth-Devices/mopeka-iot-ble) for advertisement decoding. Tank preset fixes and additions belong upstream first; this fork pulls them in through reviewed merges.

## License

Released under the MIT license, as upstream is. See `LICENSE`.
