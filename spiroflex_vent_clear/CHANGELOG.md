# Changelog

## 0.1.13

- Backend updated to v0.1.13 (commit 3821d21).

Backend v0.1.13 release notes:

- Fixed the HTTP 409 error *"another BOOST command is in progress"* when a BOOST or Kominek switch was tapped again while the previous command was still running.
- A second command now waits for the running one, up to 40 s in total, instead of being rejected. It then sees the already-changed state and completes as a verified no-op, so HA shows no error.
- HACS integration code is unchanged; its version is bumped to 0.1.13 to match the release.

## 0.1.12

- Backend updated to v0.1.12 (commit 895522d).

Backend v0.1.12 release notes:

- Fan RPM is reported only when the controller measures it. Without fan monitoring (tachometer) enabled in the installer menu, the controller reports 0 RPM while the fan runs. The bridge now returns `null` in that case, and the HA RPM sensors show *unavailable* instead of 0 rpm.
- RPM sensors are disabled by default for new installations.
- Optional sensors (comfort temperature, filter work days, RPM, service counters) are *unavailable* when the controller does not report them.

## 0.1.11

- Backend updated to v0.1.11 (commit 832a486).

Backend v0.1.11 release notes:

- **Stan pracy** now matches the official app. While the exchanger anti-freeze is active (bit 0 of `u78`), it shows **Antyzamarzanie** (`anti_freeze`) instead of the `u7151` value.
- Operating state labels verified against the vendor's evoNET device profile:
  - `heat_recovery` (14) was correct;
  - fixed 12, now `defrost` (Rozmrażanie) instead of `9600`;
  - fixed 6, now `exchanger_drainage` (Odwadnianie wymiennika) instead of `dehumidifying`.
- The HA status sensor is now an enum with Polish and English state names. A new disabled-by-default sensor shows the raw `u7151` state.
- New entities:
  - Antyzamarzanie (binary);
  - Temperatura komfortu;
  - Tryb pracy nagrzewnicy i chłodnicy (automatic / blocked);
  - Dni pracy filtra nawiewu and Dni pracy filtra wywiewu;
  - Obroty wentylatora nawiewu and Obroty wentylatora wywiewu (RPM);
  - disabled by default: Temperatura za wymiennikiem, Dni pracy urządzenia, Dni do przeglądu.
- New parameters are optional: if a controller does not report them, the entities stay unavailable, and the rest of the status still works.
- Added `docs/evonet-parameters.md` with the parameter meanings taken from the vendor profile.
- Requires Home Assistant app 0.1.11 or newer for the new values.

## 0.1.10

- App marked as **stable**. BOOST 1/2 and Kominek ON/OFF have been verified on a real controller.
- No code changes. The backend is the same as in 0.1.9.

## 0.1.9

- Fixed HTTP 502 `GET_VALUES target failed, status code: 1` from `/api/vent/status` on controllers that return `"err"` for `u7151`.
- The operating status then shows *unknown*, and all other entities keep working. Unreadable parameters are written to the app log.
- Backend source pinned to commit 96aec6e (backend release v0.1.9).

## 0.1.8

- Only the Spiroflex / ecoNET mobile app **username and password** are required.
- Backend identifiers are now built in: region, Cognito pools, app client, API Gateway and IoT endpoint. They are optional overrides in the app configuration.
- The installation is discovered automatically after login. If the account has several installations, set `installation.name` or `installation.id`. The app log lists the available installations.
- Existing configurations keep working unchanged. Leftover placeholder values from older versions (`region: eu-west-3` with empty identifiers) are replaced with the built-in defaults.
- Backend source pinned to commit 0ca9075f15bdb43ecfa50f3df08aaf8029fdf88c.

## 0.1.6

- Added per-mode BOOST cancellation endpoints: POST /api/vent/boost/1/off and /api/vent/boost/2/off.
- Stop clears only the selected BOOST bit and verifies its flag and timer without switching ventilation power off.
- Serialize BOOST commands in the backend. Repeating ON does not reset an active timer.
- Use the same validation for the legacy diagnostic write route.
- Pin backend source to commit 301c5539c87e34f274c8c9aed92a089e21f4a801 and run tests before publishing the image.
- Intended for the new ON/OFF switches in HACS integration 0.1.5; existing start endpoints remain compatible with 0.1.4.

The cancellation command must still be verified on the physical ecoVENT controller. A successful build confirms compilation and software tests, not hardware behavior. If cancellation is not confirmed by the flag and timer, the API reports an error. Do not uninstall the app or erase its configuration.
