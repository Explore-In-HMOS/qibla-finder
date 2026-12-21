# Qibla Finder

Compass that points to the Qibla. It reads the watch location, computes the great-circle bearing to the Kaaba, rotates a compass image and a Qibla marker with the rotation vector sensor, and turns the needle green when the watch faces within 5 degrees of the bearing. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Location Kit (`geoLocationManager`), Sensor Service Kit (`sensor`, `ROTATION_VECTOR`), Ability Kit (`abilityAccessCtrl`), `@system.prompt` toast |
| Permissions | `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION` (requested at start), `ohos.permission.GYROSCOPE` |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/`.

| Path | Role |
|---|---|
| `ets/pages/Index.ets` | Location polling, sensor subscription, bearing math and the UI |
| `ets/entryability/EntryAbility.ets` | Requests the location permissions after the page loads; toast when denied |
| `resources/base/media/` | `compass.jpg`, `qibla_icon.svg`, green and red `compass_needle_*.svg` |

## Before it runs

- Use a physical watch: the README states that the emulator and Previewer do not provide the rotation vector.
- Turn on location on the watch and grant the location permission.
- The first bearing appears about 5 seconds after start, and only once a location fix has arrived.

## How the direction is computed

| Value | Source |
|---|---|
| `azimuth` | Yaw from the rotation vector quaternion (x, y, z, w), 0 to 360 degrees |
| `qiblaBearing` | `greatCircleBearing(location, qiblaCoords)`, refreshed every 5 seconds from the last known location |
| Marker angle | `qiblaBearing - azimuth`; the compass image turns by `-azimuth` |

- `location` starts at 0, 0, so a bearing computed before the first fix is wrong.
- Compare angles with `bearingDiff`, which handles the wrap at 360 degrees.
- Images are sized from `screenSize` (466).

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. Tests: `entry/src/test` and `entry/src/ohosTest` hold only the DevEco template tests.

## Conventions

- Pair `sensor.on` with `sensor.off` and `setInterval` with `clearInterval` when changing the page lifecycle; the current page does not release them.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The catalog index note stays at the top of `README.md`, above the title.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
