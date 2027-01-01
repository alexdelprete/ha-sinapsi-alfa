# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Minimum supported Home Assistant version raised to 2026.12.0** - the integration uses an API
  introduced in 2026.12; the Marketplace will not offer this update to older cores.
- **Repair issues are linked to the integration entry** - the connection,
  warm-up and Modbus-conflict issues now appear on the integration's page and
  are removed together with the entry. They are kept in step with each poll:
  an issue that is still valid keeps your "ignore" choice, and a connection
  issue left over from before a Home Assistant restart is cleared by the first
  successful poll instead of lingering.
- **In-place entity ID renames** - renaming a sensor's entity ID now updates the
  entity in place instead of removing and re-adding it (Home Assistant 2026.11).
- **Marketplace category and quality tier** - the manifest declares the
  `energy.meters_monitoring` category and the Platinum quality scale tier.
- **Validation engine** - configuration and options forms use probatio, Home
  Assistant's validation engine, instead of voluptuous. No user-visible change.
- **Development tooling** - tests run on `pytest-homeassistant` 2026.11.0, the
  test package published by Home Assistant core, replacing
  `pytest-homeassistant-custom-component`.
- **Marketplace connectivity filter** - the manifest declares `modbus`.
- **Repair issues in downloaded diagnostics are redacted** - from Home Assistant 2027.1 on, the
  device name and the hosts no longer show in the repair issues that the file holds.
- **An unreachable device is logged once at info level, not as an error** - with the reason, and
  once more when it answers again. Other failures, such as invalid data, are still errors.

### Fixed

- **Setup on Home Assistant 2027.5 and later** - removed the connection class constant that
  Home Assistant deletes in 2027.5; with it the integration would no longer have loaded.

### Removed

- Local translation of the "Reconfiguration successful" message: Home
  Assistant translates it centrally since 2026.10.

## [1.13.10] - 2026-10-02

**Patch release** - Removes two deprecated Home Assistant device registry APIs
ahead of their scheduled removal, and raises the minimum supported Home
Assistant version to 2026.8.0.

### Changed

- **Minimum supported Home Assistant version raised to 2026.8.0** - HA 2026.8
  is the first release with `DeviceRegistry.async_get_device_by_identifier`,
  which this release adopts. HACS will not offer this update to installations
  running older HA cores.
- **Coordinator update timestamps now use `dt_util.utcnow()`** - Internal
  refactor aligning timestamp handling with Home Assistant conventions. No
  functional change.

### Fixed

- **Removed the deprecated `via_device` parameter from device registration** -
  Home Assistant 2026.9 deprecates the `via_device` parameter of
  `device_registry.async_get_or_create` (removal planned for HA 2027.8), and any
  explicitly passed value, including `None`, triggers the deprecation warning.
  The Alfa is registered as a single standalone device with no parent, so the
  parameter carried no information and is simply removed; no `via_device_id`
  link is needed.
- **Replaced the deprecated `device_registry.async_get_device` lookup** - HA
  2026.9 deprecates `async_get_device(identifiers={...})` because identifiers
  are no longer unique across config entries (removal planned for HA 2027.8).
  The integration no longer re-reads the device after registration at all: it
  uses the `DeviceEntry` returned by `async_get_or_create` directly.

**Full Release Notes:** [docs/releases/v1.13.10.md](docs/releases/v1.13.10.md)

**Full Changelog:** [v1.13.9...v1.13.10](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.13.9...v1.13.10)

## [1.13.9] - 2026-07-24

**Patch release** - Fixes a v1.13.8 regression that prevented all sensors from
being created when the device reports invalid production data at startup.

### Fixed

- **Sensor platform no longer crashes when production data is invalid at
  startup** - The v1.13.8 production validity gate withholds the calculated
  energy sensors from the data set until the device reports valid production
  data, but the sensor platform setup still accessed those keys directly: the
  resulting `KeyError` aborted the creation of **all** entities, leaving the
  integration with no sensors at all on an Alfa with no production data (or one
  still warming up at Home Assistant startup). The setup now tolerates absent
  keys and skips the affected calculated sensors until valid data arrives.
  Debug log provided by [@thomas166](https://github.com/thomas166) in
  [#217](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/217).

**Full Release Notes:** [docs/releases/v1.13.9.md](docs/releases/v1.13.9.md)

**Full Changelog:** [v1.13.8...v1.13.9](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.13.8...v1.13.9)

## [1.13.8] - 2026-07-23

### Changed

- **Config flow now gives distinct feedback for each connection-test outcome** - The
  setup and reconfigure flows previously reported every failure as a generic
  "Cannot connect to device". Each failure mode now maps to its own message:
  device unreachable (`cannot_connect`), reachable but Modbus communication failed
  (`modbus_error`), reachable but not reporting valid meter data yet
  (`device_warmup`), and unexpected error with details in the logs (`unknown`).
  Translated into all 10 supported languages. Refs
  [#215](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/215).

### Fixed

- **Device warm-up during setup no longer surfaces as "Unknown error"** - When the
  connection test hit the warm-up gate (device reachable but meter registers not
  yet populated), the resulting `SinapsiWarmupError` was not caught by the config
  flow and HA displayed a generic "Unknown error". The flow now catches it and
  shows the dedicated `device_warmup` message explaining the state and what to
  check if it persists. Reported by [@Bobby406562](https://github.com/Bobby406562)
  in [#215](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/215).

- **Calculated energy sensors no longer dip when the production register is
  invalid** - When `energia_prodotta < energia_immessa` (physically impossible,
  proving the production register is 0/stale — post-restart warm-up or an Alfa
  with no production data), a validity gate now holds the last valid calculated
  values instead of publishing negatives/dips that `TOTAL_INCREASING` consumers
  count as meter resets. Thanks to [@thomas166](https://github.com/thomas166)
  for the report in [#217](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/217).

- **Lifetime sensors no longer flip between value and "unknown"** - The
  stale-value guard now holds the last published value instead of publishing an
  unknown state, which used to disable the guard on the next poll and could
  lose the RestoreSensor baseline across restarts. Refs
  [#217](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/217).

- **Calculated sensor values are now rounded to 3 decimals** - Unrounded float
  sums could register as spurious decreases (e.g. `38479.123999999996` vs
  `38479.124`), triggering the stale-value guard every poll.

## [1.13.7] - 2026-05-27

**Patch release** - Fixes a hang in the TCP port reachability check that could keep
the integration stuck for ~10 minutes after a device hard reset.

### Fixed

- **`check_port()` no longer hangs after a device hard reset** - When the Alfa device
  reset abruptly without sending a TCP FIN (e.g. on a watchdog reboot), the cleanup
  call to `writer.wait_closed()` had no timeout and could block until the kernel's
  TCP timeout (~10 minutes). While blocked, the coordinator could not start new polls
  and every sensor stayed unavailable. The call is now wrapped in `asyncio.wait_for()`
  with a 2-second timeout (`CHECK_PORT_CLOSE_TIMEOUT`); normal closures still complete
  in milliseconds and only stuck sockets ever hit the limit. Hard-reset recovery time
  drops from 10+ minutes to 2-3 minutes (limited only by the warm-up gate).
  Contributed by [@M4v3r1cK87](https://github.com/M4v3r1cK87) in
  [#208](https://github.com/alexdelprete/ha-sinapsi-alfa/pull/208).
  Refs [#207](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/207).

**Full Release Notes:** [docs/releases/v1.13.7.md](docs/releases/v1.13.7.md)

**Full Changelog:** [v1.13.6...v1.13.7](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.13.6...v1.13.7)

## [1.13.6] - 2026-05-22

**Patch release** - Tightens the device warm-up gate to resume only when the device
is fully ready.

### Changed

- **Warm-up gate now requires both signals valid before trusting a poll** - v1.13.5
  rejected a poll only while `energia_prelevata` and `fascia_oraria_attuale` were
  *both* at their warm-up value (`0` / `F0`). The gate now treats the device as ready
  - and resumes publishing data - only when **both** registers are valid at the same
  time: `energia_prelevata > 0` AND a real tariff band (`fascia_oraria_attuale` other
  than `F0`). If the two registers recover on different polls, the poll stays
  rejected until the slower one catches up, so a partially-populated poll can never
  be published. Refines the warm-up gate from v1.13.5
  (reported in [#207](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/207)).

**Full Release Notes:** [docs/releases/v1.13.6.md](docs/releases/v1.13.6.md)

**Full Changelog:** [v1.13.5...v1.13.6](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.13.5...v1.13.6)

## [1.13.5] - 2026-05-22

**Patch release** - Adds a device warm-up gate that handles an edge-case energy
doubling seen after an HA restart.

### Fixed

- **Energy doubling when the device returns zeroed meter data** - In some setups -
  reported by one user - the Alfa can return `0` on every register for a few minutes
  instead of its real values (observed after an HA restart). The exact cause is not
  confirmed - it may be a slow or unreliable Chain2 link between the Alfa and the
  energy meter, or the device still initialising. This is an edge case (most
  installations never hit it), but when it happens HA's `TOTAL_INCREASING` statistics
  read the `0` as a meter
  reset and double-count the cumulative total. The v1.13.3/v1.13.4 `RestoreSensor`
  guards could not cover the first restart after upgrading from a version that never
  persisted restore data. A new warm-up gate now detects this state - with no
  dependence on prior data - and rejects the affected poll.
  (Reported in [#207](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/207))

### Added

- **Device warm-up detection** - When the device returns the warm-up signature
  described above, the API identifies it from two physically-impossible readings on
  independent registers (`energia_prelevata == 0` and `fascia_oraria_attuale == "F0"`)
  and rejects the poll so no sensor publishes zeroed data.
- **Warm-up repair notification** - A dedicated repair notification (distinct from the
  connection-failure one) is shown while the device warms up, with a recovery
  notification when data resumes. Translated into all 10 supported languages.

**Full Release Notes:** [docs/releases/v1.13.5.md](docs/releases/v1.13.5.md)

**Full Changelog:** [v1.13.4...v1.13.5](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.13.4...v1.13.5)

## [1.13.4] - 2026-05-21

**Patch release** - Extends cold-restart energy-doubling protection to all 17 energy
sensors.

### Fixed

- **Daily F1-F6 energy sensors could double-count after a Home Assistant restart** -
  v1.13.3 protected only the 5 lifetime energy sensors. The 12 daily time-band sensors
  (`energia_{prelevata,immessa}_giornaliera_f1..f6`) are also `TOTAL_INCREASING` and
  were left exposed to the device warm-up `0` being read as a meter reset. All 17
  energy sensors are now protected.

### Changed

- **Reworked cold-restart protection into a metadata-driven two-guard model** (ported
  from the sibling `ha-abb-fimer-pvi-vsn-rest` integration). A `sensor_scope` tag
  (`lifetime`/`periodic`) plus `state_class` drive two `native_value` guards: Guard 1
  blocks decreases on lifetime sensors during normal operation (daily sensors excluded
  so their midnight reset works); Guard 2 holds any accumulating sensor below its
  `RestoreSensor` baseline through the post-restart warm-up. The restored baseline is
  kept on the entity instead of written back into coordinator data.
- `RestoreSensor` restore logic now applies only to the 17 accumulating energy sensors.

**Full Release Notes:** [docs/releases/v1.13.4.md](docs/releases/v1.13.4.md)

**Full Changelog:** [v1.13.3...v1.13.4](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.13.3...v1.13.4)

## [1.13.3] - 2026-05-21

**Patch release** - Prevents cumulative energy sensors from dropping to 0 after a
Home Assistant restart.

### Fixed

- **Cumulative energy sensors dropped to 0 after a Home Assistant restart** - The
  Alfa device returns `0` on its cumulative energy registers for ~100 seconds after
  a reboot (device warm-up) before the real meter value reappears. The v1.2.12
  decrease-rejection guard protected against a device reboot while HA kept running,
  but not against an HA restart: the in-memory baseline is reset to `0` on restart,
  so the warm-up `0` was published as the first state and HA's `TOTAL_INCREASING`
  statistics double-counted it as a meter reset. Sensors now use `RestoreSensor` to
  recover their last known value on startup, giving the existing guard a baseline
  that survives the restart.
  (Fixes [#206](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/206))

**Full Release Notes:** [docs/releases/v1.13.3.md](docs/releases/v1.13.3.md)

**Full Changelog:** [v1.13.2...v1.13.3](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.13.2...v1.13.3)

## [1.13.2] - 2026-04-19

**Patch release** - Completes the 1 W precision fix from v1.13.1 by making the
extra decimal visible in the UI for power sensors.

### Fixed

- **Power sensors still displayed with 10 W granularity after v1.13.1** -
  v1.13.1 preserved 1 W precision in the stored value, but HA's default display
  precision for the POWER device class caps at 2 decimals, so the extra decimal
  was still hidden in the UI. The integration now sets
  `suggested_display_precision=3` on POWER sensors, which bypasses the cap
  (e.g. `0.332 kW` instead of `0.33 kW`). ENERGY sensors keep the 2-decimal
  default — cumulative kWh totals gain nothing visually from a third decimal,
  and the stored value still carries 1 Wh precision for the Energy Dashboard.
- **Correction to v1.13.1 release notes** - The v1.13.1 notes claimed HA's
  default display precision for kW/kWh is already 3 decimals. That claim was
  incorrect — the current HA default caps at 2 decimals.

**Full Release Notes:** [docs/releases/v1.13.2.md](docs/releases/v1.13.2.md)

**Full Changelog:** [v1.13.1...v1.13.2](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.13.1...v1.13.2)

## [1.13.1] - 2026-03-01

**Patch release** - Preserves 1 W / 1 Wh precision on power and energy sensors.

### Fixed

- **Power and energy values were truncated to 10 W / 10 Wh granularity** - The
  API rounded converted kW/kWh values to 2 decimal places, discarding the 3rd
  decimal that carries the 1 W / 1 Wh precision the Alfa device actually reports
  (e.g. 332 W became 0.33 kW → 330 W). Rounding now uses 3 decimals, preserving
  the device's native precision. Home Assistant's default display precision for
  POWER (kW) and ENERGY (kWh) sensors is already 3 decimals, so the improvement
  is visible immediately.

Thanks to **asp Andrea** on the HA community forum for reporting the issue.

**Full Release Notes:** [docs/releases/v1.13.1.md](docs/releases/v1.13.1.md)

**Full Changelog:** [v1.13.0...v1.13.1](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.13.0...v1.13.1)

## [1.13.0] - 2026-02-27

**Minor release** - Fixes energy over-counting caused by Alfa firmware register timing and upgrades ModbusLink.

### Fixed

- **Fixed energy over-counting in calculated sensors** - The Alfa firmware updates `energia_prodotta`
  ~55-60s before `energia_immessa` on its ~15-minute internal cycle. This desynchronization caused
  calculated sensors (`energia_auto_consumata`, `energia_consumata`) to oscillate between polls, and
  HA's `TOTAL_INCREASING` state class treated each dip as a meter reset, causing significant
  over-counting. The fix implements a sync guard that waits for both base sensors to update before
  recalculating, with a time-based timeout fallback for single-sensor-changing periods.
- **Fixed consumed energy sensor freezing at night** - `energia_consumata` was locked inside the sync
  guard. When PV production stops, the consumed sensor froze overnight. Moved outside the sync guard.
- **Fixed cross-midnight timing artifact** - Added quiescent reconciliation to prevent stale values
  from carrying over to the next day's utility meters.
- **Fixed debug log spam during nighttime** - Sync waiting messages only fire when relevant.

### Changed

- **Upgraded ModbusLink from v1.4.2 to v1.5.1** - Adds separate `connection_timeout` (5s) for
  faster detection of unreachable devices.

**Full Release Notes:** [docs/releases/v1.13.0.md](docs/releases/v1.13.0.md)

**Full Changelog:** [v1.2.12...v1.13.0](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.12...v1.13.0)

## [1.2.13-beta.7] - 2026-02-25

**Beta release** - Replaces poll-count timeout with time-based timeout to fix overcounting
at short scan intervals.

### Bug Fixes

- **Fixed sync guard timeout too short with fast polling** - The poll-count-based
  `SYNC_TIMEOUT_POLLS` broke with scan intervals shorter than 60s (e.g., 10s polling x 3 polls
  = 30s timeout, too short for the ~55s firmware delay). Replaced with time-based
  `SYNC_TIMEOUT_SECONDS = 120` using `time.monotonic()`, which works correctly regardless
  of scan interval.

**Full Release Notes:** [docs/releases/v1.2.13-beta.7.md](docs/releases/v1.2.13-beta.7.md)

**Full Changelog:** [v1.2.13-beta.6...v1.2.13-beta.7](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.13-beta.6...v1.2.13-beta.7)

## [1.2.13-beta.6] - 2026-02-25

**Beta release** - Fixes daily autoconsumption overcounting caused by aggressive sync guard timeout.

### Bug Fixes

- **Fixed autoconsumption = production overcounting** - `SYNC_TIMEOUT_POLLS` was 2, which was too
  aggressive for the firmware's ~60s immessa delay. The timeout fired with stale `immessa`, producing
  an overshoot followed by a dip that `TOTAL_INCREASING` misinterpreted as a meter reset. Increased
  timeout to 3 polls, giving `immessa` safe margin to be caught as "both fresh".

**Full Release Notes:** [docs/releases/v1.2.13-beta.6.md](docs/releases/v1.2.13-beta.6.md)

**Full Changelog:** [v1.2.13-beta.5...v1.2.13-beta.6](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.13-beta.5...v1.2.13-beta.6)

## [1.2.13-beta.5] - 2026-02-25

**Beta release** - Adds quiescent reconciliation to eliminate cross-midnight timing artifact
in self-consumption utility meters.

### Bug Fixes

- **Fixed cross-midnight timing artifact in `energia_auto_consumata`** - The sync guard that
  prevents oscillation double-counting would freeze `auto_consumata` when production stops
  (sunset), holding any residual gap overnight. Daily utility meters attributed the catch-up
  delta to the wrong day, causing `self-consumed = production` despite exports. The fix adds
  quiescent reconciliation: when both base sensors stop changing, force-align `auto_consumata`
  with `prodotta - immessa`. Zero oscillation risk during quiescent periods.

**Full Release Notes:** [docs/releases/v1.2.13-beta.5.md](docs/releases/v1.2.13-beta.5.md)

**Full Changelog:** [v1.2.13-beta.4...v1.2.13-beta.5](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.13-beta.4...v1.2.13-beta.5)

## [1.2.13-beta.4] - 2026-02-25

**Beta release** - Upgrades ModbusLink to v1.5.1 with separate connection timeout.

### Changed

- **Upgraded ModbusLink from v1.4.2 to v1.5.1** - Adds `connection_timeout` parameter for TCP
  connection establishment, separate from the data operation timeout. Connection timeout is set
  to 5 seconds (fixed), while the user-configurable timeout (default 10s) covers Modbus read/write
  operations. This improves error detection for unreachable devices.

**Full Release Notes:** [docs/releases/v1.2.13-beta.4.md](docs/releases/v1.2.13-beta.4.md)

**Full Changelog:** [v1.2.13-beta.3...v1.2.13-beta.4](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.13-beta.3...v1.2.13-beta.4)

## [1.2.13-beta.3] - 2026-02-24

**Beta release** - Fixes consumed energy sensor freezing when production stops.

### Bug Fixes

- **Fixed `energia_consumata` freezing when production stops** - The consumed energy sensor was
  locked inside the sync guard alongside `energia_auto_consumata`. When PV production stops
  (evening/night), the sync guard stays closed because `prodotta`/`immessa` stop changing,
  but `prelevata` (import) keeps growing. The consumed sensor froze for 10-14 hours nightly.
  The fix moves `energia_consumata` outside the sync guard so it always reflects the latest
  `prelevata` value. Safe for `TOTAL_INCREASING` (sum of two non-decreasing values).
- **Fixed debug log spam during nighttime** - Sync waiting message now only fires when one sensor
  is actually fresh, not on every idle poll.

**Full Release Notes:** [docs/releases/v1.2.13-beta.3.md](docs/releases/v1.2.13-beta.3.md)

**Full Changelog:** [v1.2.13-beta.2...v1.2.13-beta.3](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.13-beta.2...v1.2.13-beta.3)

## [1.2.13-beta.2] - 2026-02-24

**Beta release** - Fixes sync mechanism that failed to prevent oscillation under real-world conditions.

### Bug Fixes

- **Fixed sync timeout counter poisoned by idle polls** - The v1.2.13-beta.1 sync mechanism's
  timeout counter incremented on every poll, including idle polls where neither sensor changed.
  During the ~14 minutes between firmware updates, the counter would cycle to near-timeout,
  causing ~50% of firmware updates to calculate with desynchronized values. The fix resets
  the counter when neither sensor has changed, ensuring a full timeout window for each
  actual firmware update.

**Full Release Notes:** [docs/releases/v1.2.13-beta.2.md](docs/releases/v1.2.13-beta.2.md)

**Full Changelog:** [v1.2.13-beta.1...v1.2.13-beta.2](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.13-beta.1...v1.2.13-beta.2)

## [1.2.13-beta.1] - 2026-02-23

**Beta release** - Fixes ~264% over-counting in calculated energy sensors caused by Alfa firmware
register timing. Testing required.

### 🐛 Bug Fixes

- **Fixed energy over-counting in calculated sensors** - The Alfa firmware updates `energia_prodotta`
  ~1 min before `energia_immessa` on a ~15-min cycle. The calculated difference oscillated between polls,
  and HA's `TOTAL_INCREASING` state class treated each dip as a meter reset, causing ~264% over-counting
  on `energia_auto_consumata` and `energia_consumata`. The fix synchronizes calculation to wait for both
  base sensors to update before recalculating, with a 2-poll timeout fallback.

### ⚠️ User Action Required

Utility meters or template sensors based on `energia_auto_consumata` or `energia_consumata` will have
inflated historical values. See release notes for remediation steps.

**Full Release Notes:** [docs/releases/v1.2.13-beta.1.md](docs/releases/v1.2.13-beta.1.md)

**Full Changelog:** [v1.2.12...v1.2.13-beta.1](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.12...v1.2.13-beta.1)

## [1.2.12] - 2026-02-18

**Patch release** - Protects cumulative energy sensors from device reboot zeroed readings.

### 🐛 Bug Fixes

- **Fixed energy dashboard corruption from device reboots** - When the Alfa device reboots
  (e.g., due to blocked internet access), it briefly returns 0 for all Modbus registers.
  The integration now validates cumulative energy sensors (`energia_prelevata`, `energia_immessa`,
  `energia_prodotta`) and rejects values that decrease, preserving the last valid reading.
  (Fixes [#196](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/196))

Thanks to [@M4v3r1cK87](https://github.com/M4v3r1cK87) for reporting and helping diagnose the issue!

**Full Release Notes:** [docs/releases/v1.2.12.md](docs/releases/v1.2.12.md)

**Full Changelog:** [v1.2.11...v1.2.12](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.11...v1.2.12)

## [1.2.11] - 2026-02-07

**Patch release** - Fixes multi-device support bug and Hassfest validation.

### 🐛 Bug Fixes

- **Fixed multi-device support** - Changed `single_config_entry` from `true` to `false` in manifest.json.
  The codebase already supported multiple devices, but this setting blocked adding more than one.
  (Fixes [#195](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/195))
- **Fixed Hassfest validation** - Removed URLs from translation description strings

Thanks to [@jnob1](https://github.com/jnob1) for reporting the multi-device issue!

**Full Release Notes:** [docs/releases/v1.2.11.md](docs/releases/v1.2.11.md)

**Full Changelog:** [v1.2.10...v1.2.11](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.10...v1.2.11)

## [1.2.10] - 2026-01-26

**Patch release** - Implements ModbusLink 1.4.2 flush() pattern for robust error recovery.

### ✨ New Features

- **ModbusLink 1.4.2 flush() pattern** - Lightweight error recovery using new `flush()` method

### 📦 Dependencies

- Updated `modbuslink` requirement to `~=1.4.2` (compatible release specifier)

**Full Release Notes:** [docs/releases/v1.2.10.md](docs/releases/v1.2.10.md)

**Full Changelog:** [v1.2.9...v1.2.10](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.9...v1.2.10)

## [1.2.9] - 2026-01-25

**Patch release** - Adds modbuslink version to startup log for easier debugging.

### ✨ New Features

- **ModbusLink version in startup log** - Shows installed modbuslink version at startup

**Full Release Notes:** [docs/releases/v1.2.9.md](docs/releases/v1.2.9.md)

**Full Changelog:** [v1.2.8...v1.2.9](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.8...v1.2.9)

## [1.2.8] - 2026-01-25

**Patch release** - Fixes compatibility with ModbusLink 1.4.x and Home Assistant 2026.1.3+.

### 🐛 Bug Fixes

- **Fixed ModbusLink 1.4.x compatibility** - Updated imports to use renamed exception classes
  (Fixes [#193](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/193))

### 📦 Dependencies

- Updated `modbuslink` requirement from `>=1.3.2` to `>=1.4.1`

**Full Release Notes:** [docs/releases/v1.2.8.md](docs/releases/v1.2.8.md)

**Full Changelog:** [v1.2.7...v1.2.8](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.7...v1.2.8)

## [1.2.7] - 2026-01-16

**Patch release** - Adds Modbus integration conflict detection to prevent connection issues.

### ✨ New Features

- **Modbus conflict detection** - Detects if Home Assistant's built-in Modbus integration is configured for the
  same device and blocks setup with a clear error message
- **Runtime conflict detection** - Creates a repair issue if Modbus integration is added after setup
- **IP vs hostname resolution** - Properly compares IP addresses even when configs use different formats

### 📝 Documentation

- **README updated** - Added "Important: Modbus Integration Conflict" section before installation
- **Translations** - Added conflict messages in all 10 supported languages

### 🧪 Testing

- **98% test coverage** - Added 24 comprehensive tests for conflict detection

**Full Release Notes:** [docs/releases/v1.2.7.md](docs/releases/v1.2.7.md)

**Full Changelog:** [v1.2.6...v1.2.7](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.6...v1.2.7)

## [1.2.6] - 2026-01-09

**Patch release** - Fixes empty recovery script validation error in options flow.

### 🐛 Bug Fixes

- **Fixed empty recovery script validation** - When saving options with an empty recovery script field, the form
  no longer shows "Entity is neither a valid entity ID nor a valid UUID" error
  (Fixes [#190](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/190))

**Full Release Notes:** [docs/releases/v1.2.6.md](docs/releases/v1.2.6.md)

**Full Changelog:** [v1.2.5...v1.2.6](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.5...v1.2.6)

## [1.2.5] - 2026-01-08

**Patch release** - Lower minimum polling interval for faster sensor updates.

### ✨ Improvements

- **Lower minimum polling interval** - Reduced from 30s to 10s for more responsive sensor updates (Addresses [#74](https://github.com/alexdelprete/ha-sinapsi-alfa/issues/74))

Thanks to [@sigitm](https://github.com/sigitm) for the feature request!

**Full Release Notes:** [docs/releases/v1.2.5.md](docs/releases/v1.2.5.md)

**Full Changelog:** [v1.2.4...v1.2.5](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.4...v1.2.5)

## [1.2.4] - 2026-01-04

**Patch release** - Recovery notifications and test infrastructure improvements.

### 🐛 Bug Fixes

- **Fixed recovery notification display** - Switched from HA repair issues to `persistent_notification` for
  recovery notifications. When clicking the notification, the full message with timestamps now displays correctly.
- **Fixed duplicate notifications** - Recovery notifications no longer appear twice after acknowledging.

### 🧪 Testing Improvements

- **Improved test coverage** - Increased from 87% to 95%+ with comprehensive test suite
- **Fixed test infrastructure** - Enabled full Home Assistant integration tests in CI

**Full Release Notes:** [docs/releases/v1.2.4.md](docs/releases/v1.2.4.md)

**Full Changelog:** [v1.2.3...v1.2.4](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.3...v1.2.4)

## [1.2.3] - 2026-01-02

**Patch release** - Documentation improvements for development workflow.

### 📝 Documentation

- **Testing directives** - Added critical directive: never modify production code to make tests pass
- **Pre-commit mandatory** - Pre-commit checks now required before ANY commit (not just push)
- **CI testing recommendation** - Recommend running tests via CI only for consistent environment
- **Release Readiness Checklist** - Added mandatory checklist verification before tag/release
- **Download badge requirement** - All release notes must include download badge at top

**Full Release Notes:** [docs/releases/v1.2.3.md](docs/releases/v1.2.3.md)

**Full Changelog:** [v1.2.2...v1.2.3](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.2...v1.2.3)

## [1.2.2] - 2026-01-02

**Patch release** - Code quality improvements and hassfest validation fix.

### 🧹 Code Quality

- **Pre-commit hooks** - Added comprehensive pre-commit configuration (ruff, jsonlint, yamllint, pymarkdown)

### 🐛 Bug Fixes

- **Fixed hassfest validation** - Removed invalid `fix_flow` sections from translation files (issues using
  `ConfirmRepairFlow` don't need custom translations)

**Full Release Notes:** [docs/releases/v1.2.2.md](docs/releases/v1.2.2.md)

**Full Changelog:** [v1.2.1...v1.2.2](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.1...v1.2.2)

## [1.2.1] - 2026-01-02

**Stable release** - Feature alignment with ha-4noks-elios4you v1.1.0.

### ✨ New Features

- **Device triggers** - Home Assistant device automation triggers for connectivity events:
  - `device_unreachable` - Network/connection issues
  - `device_not_responding` - Modbus communication errors
  - `device_recovered` - Device back online
- **Configurable repair notifications** - New options in integration settings:
  - Toggle to enable/disable repair notifications
  - Configurable failure threshold (1-10)
  - Optional recovery script execution
- **Recovery script support** - Execute a script when failure threshold is reached
- **Recovery notifications** - Informative notification when device recovers with downtime details
- **Enhanced Options Flow UI** - Modern selectors (EntitySelector, NumberSelector)

### 🔧 Improvements

- **Config Entry VERSION 3** - Automatic migration from v2 with new options
- **Downtime tracking** - Track failure start time for accurate downtime reporting

**Full Release Notes:** [docs/releases/v1.2.1.md](docs/releases/v1.2.1.md)

**Full Changelog:** [v1.2.0...v1.2.1](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.2.0...v1.2.1)

## [1.2.0] - 2025-12-29

**Stable release** - Gold tier Quality Scale compliance with enterprise-grade features.

### ✨ New Features

- **Diagnostics support** - Download debug info from integration menu
- **Repair issues** - Automatic repair issue after 3 consecutive connection failures
- **Icon translations** - Custom icons for all 24 sensors via icons.json
- **Entity translations** - 10 languages (de, en, es, et, fi, fr, it, nb, pt, sv)
- **Exception translations** - Error messages in user's language
- **Entity disabled by default** - F1-F6 time band sensors disabled by default
- **Improved terminology** - Changed from Drawn/Fed to Imported/Exported

### 🔧 Improvements

- **Full type annotations** - mypy strict typing compliance
- **Comprehensive test suite** - 95% coverage threshold
- **pyproject.toml consolidation** - Modern Python packaging
- **GitHub Actions CI** - Automated testing workflow

**Full Release Notes:** [docs/releases/v1.2.0.md](docs/releases/v1.2.0.md)

**Full Changelog:** [v1.1.11...v1.2.0](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.11...v1.2.0)

## [1.1.12-beta.1] - 2025-12-29

**Beta release** - Gold tier Quality Scale implementation. Testing required.

### ✨ New Features

- **Diagnostics support** - Download debug info from integration menu
- **Repair issues** - Automatic repair issue after 3 consecutive connection failures
- **Icon translations** - Custom icons for all 24 sensors via icons.json
- **Entity translations** - 10 languages (de, en, es, et, fi, fr, it, nb, pt, sv)
- **Exception translations** - Error messages in user's language
- **Entity disabled by default** - F1-F6 time band sensors disabled by default

### 🔧 Improvements

- **Full type annotations** - mypy strict typing compliance
- **95% test coverage** - Increased from 85%
- **README restructured** - Proper markdown formatting

**Full Release Notes:** [docs/releases/v1.1.12-beta.1.md](docs/releases/v1.1.12-beta.1.md)

**Full Changelog:** [v1.1.11...v1.1.12-beta.1](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.11...v1.1.12-beta.1)

## [1.1.11] - 2025-12-27

**Stable release** - Config entry migration and options flow improvements.

### ⚠️ Breaking Changes

- **Config Entry v2** - Migration from v1 to v2 (automatic)

### ✨ Improvements

- **OptionsFlowWithReload** - Options changes now auto-reload integration
- **Better type hints** - Improved code quality in config flow
- **Cleaner code** - Removed legacy migration code, improved method naming

### 🐛 Bug Fixes

- **Options Flow** - Fixed initialization error

**Full Release Notes:** [docs/releases/v1.1.11.md](docs/releases/v1.1.11.md)

**Full Changelog:** [v1.1.10...v1.1.11](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.10...v1.1.11)

## [1.1.11-beta.2] - 2025-12-27

**Beta release** - Fixes options flow error from beta.1.

### 🐛 Bug Fixes

- **Options Flow** - Fixed "500 Internal Server Error" when opening options

**Full Release Notes:** [docs/releases/v1.1.11-beta.2.md](docs/releases/v1.1.11-beta.2.md)

**Full Changelog:** [v1.1.11-beta.1...v1.1.11-beta.2](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.11-beta.1...v1.1.11-beta.2)

## [1.1.11-beta.1] - 2025-12-27

**Beta release** - Config entry migration and options flow improvements. Testing required.

### ⚠️ Breaking Changes

- **Config Entry v2** - Migration from v1 to v2 (automatic, but please verify)

### ✨ Improvements

- **OptionsFlowWithReload** - Options changes now auto-reload integration
- **Better type hints** - Improved code quality in config flow
- **Cleaner code** - Removed legacy migration code, improved method naming

**Full Release Notes:** [docs/releases/v1.1.11-beta.1.md](docs/releases/v1.1.11-beta.1.md)

**Full Changelog:** [v1.1.10...v1.1.11-beta.1](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.10...v1.1.11-beta.1)

## [1.1.10] - 2025-12-25

**Patch release** - Updates ModbusLink to 1.3.2 for English-only error messages.

### ✨ Improvements

- **English-only errors** - Exception messages are now fully in English (ModbusLink 1.3.2)
- **Updated ModbusLink dependency** - Bumped from `>=1.3.1` to `>=1.3.2`

**Full Release Notes:** [docs/releases/v1.1.10.md](docs/releases/v1.1.10.md)

**Full Changelog:** [v1.1.9...v1.1.10](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.9...v1.1.10)

## [1.1.9] - 2025-12-24

**Patch release** - Improves protocol error recovery to reduce recovery time.

### 🐛 Bug Fixes

- **Faster protocol error recovery** - Increased reset delay from 0.5s to 1.0s to better clear TCP buffers
- **Early abort on cascade errors** - If 3+ protocol errors occur in a single update cycle, abort early instead of
  retrying all batches (reduces worst-case recovery from ~3 minutes to under 1 minute)

**Full Release Notes:** [docs/releases/v1.1.9.md](docs/releases/v1.1.9.md)

**Full Changelog:** [v1.1.8...v1.1.9](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.8...v1.1.9)

## [1.1.8] - 2025-12-21

**Patch release** - Fixes integration reload and improves protocol error recovery.

### 🐛 Bug Fixes

- **Fixed integration reload** - Added missing `close()` method to API class, allowing integration to reload without
  requiring Home Assistant restart
- **Improved protocol error recovery** - Transaction ID mismatch and CRC errors now trigger connection reset and retry
  instead of immediate failure
- **Added connection reset method** - New `_reset_connection()` clears stale responses by closing and reopening the transport

**Full Release Notes:** [docs/releases/v1.1.8.md](docs/releases/v1.1.8.md)

**Full Changelog:** [v1.1.7...v1.1.8](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.7...v1.1.8)

______________________________________________________________________

## [1.1.7] - 2025-12-19

**Patch release** - Fixes ModbusLink import path for Language and ModbusLogger.

### 🐛 Bug Fixes

- **Fixed ModbusLink import path** - Import `Language` and `ModbusLogger` from `modbuslink.utils.logging` (not exported
  from main package)

**Full Release Notes:** [docs/releases/v1.1.7.md](docs/releases/v1.1.7.md)

**Full Changelog:** [v1.1.6...v1.1.7](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.6...v1.1.7)

______________________________________________________________________

## [1.1.6] - 2025-12-19

**Patch release** - Fixes critical ModbusLink version requirement bug.

### 🐛 Bug Fixes

- **Fixed ModbusLink requirement** - Changed from `>=1.3.2` (doesn't exist) to `>=1.3.1` (correct version with language support)

**Full Release Notes:** [docs/releases/v1.1.6.md](docs/releases/v1.1.6.md)

**Full Changelog:** [v1.1.5...v1.1.6](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.5...v1.1.6)

______________________________________________________________________

## [1.1.5] - 2025-12-18

**Minor release** - Updates ModbusLink to v1.3.1 with English logging support.

### ✨ Improvements

- **English-only logging** - Configure ModbusLink to use English logging (fixes mixed Chinese/English log messages)
- **Updated ModbusLink dependency** - Bumped from `>=1.2.0` to `>=1.3.1`

Thanks to the ModbusLink developer ([@Miraitowa-la](https://github.com/Miraitowa-la)) for the quick fix!

**Full Release Notes:** [docs/releases/v1.1.5.md](docs/releases/v1.1.5.md)

**Full Changelog:** [v1.1.4...v1.1.5](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.4...v1.1.5)

______________________________________________________________________

## [1.1.4] - 2025-12-18

**Patch release** - Changes Connection Timeout from slider to number input field.

### 🐛 Bug Fixes

- **Changed Connection Timeout to number input** - Replaced slider with text input field for better UX (matches Polling
  Period style)
- **Added timeout bounds enforcement** - Coordinator now enforces 5-60s range like scan_interval

**Full Release Notes:** [docs/releases/v1.1.4.md](docs/releases/v1.1.4.md)

**Full Changelog:** [v1.1.3...v1.1.4](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.3...v1.1.4)

______________________________________________________________________

## [1.1.3] - 2025-12-18

**Patch release** - Fixes Connection Timeout slider description display issue.

### 🐛 Bug Fixes

- **Fixed Connection Timeout description display** - Removed `data_description` for slider fields (doesn't render
  properly in HA UI), moved range info back to field label

**Full Release Notes:** [docs/releases/v1.1.3.md](docs/releases/v1.1.3.md)

**Full Changelog:** [v1.1.2...v1.1.3](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.2...v1.1.3)

______________________________________________________________________

## [1.1.2] - 2025-12-18

**Patch release** - Fixes UI translation issues in configuration flow.

### 🐛 Bug Fixes

- **Fixed missing translation for Skip MAC Detection** - Checkbox now shows proper label instead of variable name
- **Improved Connection Timeout field** - Shortened label with detailed description below for better spacing

### 📝 Documentation

- Added `data_description` sections to translation files for enhanced field descriptions
- Updated Portuguese translations for new fields

**Full Release Notes:** [docs/releases/v1.1.2.md](docs/releases/v1.1.2.md)

**Full Changelog:** [v1.1.1...v1.1.2](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.1...v1.1.2)

______________________________________________________________________

## [1.1.1] - 2025-12-18

**Patch release** - Fixes VPN connection timeout and adds Skip MAC Detection option.

### 🐛 Bug Fixes

- **Fixed VPN connection timeout** - MAC retrieval now happens before Modbus connection, preventing connection death
  during long network operations (Fixes #180)
- **Reduced MAC retry attempts** - Changed from 10 to 5 for faster fallback on high-latency networks

### ✨ New Features

- **Skip MAC Detection option** - New configuration option for VPN users to bypass MAC address retrieval and eliminate
  startup delay

Thanks to Lorenzo Canale ([@lorenzocanalelc](https://github.com/lorenzocanalelc)) for the detailed debug logs that
helped identify the root cause.

**Full Release Notes:** [docs/releases/v1.1.1.md](docs/releases/v1.1.1.md)

**Full Changelog:** [v1.1.0...v1.1.1](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.1.0...v1.1.1)

______________________________________________________________________

## [1.1.0] - 2025-12-17

**Minor release** - User-configurable connection timeout for VPN/high-latency networks.

### ✨ New Features

- **User-configurable timeout** - New `timeout` parameter (5-60 seconds) in config flow and options (Addresses #180)
- **Increased default timeout** - Changed from 3-5s to 10s for better compatibility with typical networks

### 📝 Documentation

- Added ModbusLink documentation hint to CLAUDE.md
- Updated configuration parameters documentation

Thanks to Lorenzo Canale ([@lorenzocanalelc](https://github.com/lorenzocanalelc)) for reporting the VPN connection issue.

**Full Release Notes:** [docs/releases/v1.1.0.md](docs/releases/v1.1.0.md)

**Full Changelog:** [v1.0.1...v1.1.0](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.0.1...v1.1.0)

______________________________________________________________________

## [1.0.1] - 2025-12-11

**Patch release** - Fixes inverted import/export sensor icons.

### 🐛 Bug Fixes

- **Fixed inverted import/export icons** - Swapped `transmission-tower-import` and `transmission-tower-export` icons to
  match grid perspective (Fixes #178)

Thanks to Marco Lusini ([@met67](https://github.com/met67)) for reporting.

**Full Release Notes:** [docs/releases/v1.0.1.md](docs/releases/v1.0.1.md)

**Full Changelog:** [v1.0.0...v1.0.1](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.0.0...v1.0.1)

______________________________________________________________________

## [1.0.0] - 2025-12-07

**Major release** - ModbusLink migration with 7x performance improvement.

### 🚀 Performance Improvements

- **7x faster data collection** - 3.8s → 0.5s per update cycle
- **75% fewer Modbus requests** - 5 batch reads instead of 20 individual reads
- **Batch register reads** - Groups consecutive registers for efficiency

### 🔄 Breaking Changes

- **ModbusLink Migration** - Replaced pymodbus with ModbusLink library
- **Removed deprecated files** - `pymodbus_constants.py` and `pymodbus_payload.py` deleted

### 🐛 Bug Fixes

- **Fixed IPv4/IPv6 connection timeout** - Forces IPv4 to avoid dual-stack issues
- **Fixed Transaction ID mismatch** - Sequential batch reads for protocol compliance

### ✨ Code Improvements

- **Modern async API** - Native asyncio with context manager support
- **Enhanced debug logging** - Sensor values logged during data collection
- **Layered error handling** - Retry transient errors, fail fast on protocol errors
- **Cleaner codebase** - Removed 663 lines of deprecated pymodbus code

### ⚠️ Requirements

- Home Assistant 2025.10.0 or newer
- Python 3.13.2 or newer

**Full Release Notes:** [docs/releases/v1.0.0.md](docs/releases/v1.0.0.md)

**Full Changelog:** [v0.5.0...v1.0.0](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v0.5.0...v1.0.0)

______________________________________________________________________

## [1.0.0-beta.4] - 2025-12-07

**Protocol fix** - Sequential batch reads to avoid Transaction ID mismatches.

### 🐛 Bug Fixes

- **Fixed Transaction ID mismatch** - Replaced parallel `asyncio.gather()` with sequential batch reads (Modbus TCP
  can't handle concurrent requests on single connection)

### ⚠️ Beta Notice

ModbusLink is in **Alpha status** (Development Status 3). This release requires extensive testing.

**Full Release Notes:** [docs/releases/v1.0.0-beta.4.md](docs/releases/v1.0.0-beta.4.md)

**Full Changelog:** [v1.0.0-beta.3...v1.0.0-beta.4](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.0.0-beta.3...v1.0.0-beta.4)

______________________________________________________________________

## [1.0.0-beta.3] - 2025-12-07

**Connection fix** - Force IPv4 to avoid dual-stack timeout issues.

### 🐛 Bug Fixes

- **Fixed connection timeout** - `check_port()` now forces IPv4 (`socket.AF_INET`) to avoid timeouts when device only
  supports IPv4 but DNS returns IPv6 first

### ⚠️ Beta Notice

ModbusLink is in **Alpha status** (Development Status 3). This release requires extensive testing.

**Full Release Notes:** [docs/releases/v1.0.0-beta.3.md](docs/releases/v1.0.0-beta.3.md)

**Full Changelog:** [v1.0.0-beta.2...v1.0.0-beta.3](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.0.0-beta.2...v1.0.0-beta.3)

______________________________________________________________________

## [1.0.0-beta.2] - 2025-12-07

**Performance optimization** - ModbusLink best practices implementation.

### 🚀 Performance Improvements

- **Batch register reads** - 5 batches instead of 20 individual reads (~75% reduction)
- **Parallel batch reads** - Uses `asyncio.gather()` for concurrent execution (~4x faster)
- **Removed unnecessary lock** - `self._lock` removed since coordinator already serializes

### ✨ Code Improvements

- **Context manager usage** - `async with self._client:` for automatic connection handling
- **Layered error handling** - Retry transient errors, fail fast on protocol errors
- **Dynamic sensor mapping** - `SENSOR_MAP` built from `SENSOR_ENTITIES` + `REGISTER_BATCHES`

### 🧹 Code Quality

- Fixed ruff linting issues across all source files
- Fixed Pylance type errors with proper `BaseException` handling

### ⚠️ Beta Notice

ModbusLink is in **Alpha status** (Development Status 3). This release requires extensive testing.

**Full Release Notes:** [docs/releases/v1.0.0-beta.2.md](docs/releases/v1.0.0-beta.2.md)

**Full Changelog:** [v1.0.0-beta.1...v1.0.0-beta.2](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v1.0.0-beta.1...v1.0.0-beta.2)

______________________________________________________________________

## [1.0.0-beta.1] - 2025-12-06

**Major architectural change** - Migration from pymodbus to ModbusLink library.

### 🔄 Breaking Changes

- **Modbus Library Migration** - Switched from `pymodbus>=3.11.2` to `modbuslink>=1.2.0`
- **Removed deprecated files** - `pymodbus_constants.py` and `pymodbus_payload.py` deleted

### ✨ Improvements

- **Modern async API** - Native asyncio with `AsyncModbusClient` and `AsyncTcpTransport`
- **Cleaner codebase** - Removed 663 lines of deprecated pymodbus payload decoder code
- **Simplified register decoding** - Direct `List[int]` return from read operations
- **Better exception handling** - Structured `ModbusConnectionError`, `ModbusTimeoutError`, `ModbusException`

### ⚠️ Beta Notice

ModbusLink is in **Alpha status** (Development Status 3). This release requires extensive testing.

**Full Release Notes:** [docs/releases/v1.0.0-beta.1.md](docs/releases/v1.0.0-beta.1.md)

**Full Changelog:** [v0.5.0...v1.0.0-beta.1](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v0.5.0...v1.0.0-beta.1)

______________________________________________________________________

## [0.5.0] - 2025-10-15

Official stable release with Python 3.13 support, Home Assistant 2025.10 compatibility, comprehensive code quality
improvements, and critical bug fixes.

### 🚀 Platform Compatibility

- **Python 3.13 Support** - Required for Home Assistant 2025.10.2+ (which requires Python >= 3.13.2)
- **Home Assistant 2025.10 Compatibility** - Updated minimum HA requirement to 2025.10.0
- **Updated Dependencies** - pymodbus 3.11.2, homeassistant 2025.10.2, HACS minimum 2025.10.0

### 🐛 Critical Bug Fixes

- **Fixed Sensor Availability** - Sensors now properly show as "unavailable" when device is offline
- **Fixed Resource Leak** - Integration unload now properly cleans up resources
- **Fixed Connection Health Tracking** - Better error recovery and diagnostics

### ✨ Code Quality Improvements

- Created centralized logging helpers with consistent context-based format
- Added custom exception classes: `SinapsiConnectionError`, `SinapsiModbusError`
- Improved validation with constants and better config flow UX
- Code modernization with `@callback` decorators and proper cleanup patterns

### 📦 Dependencies & CI/CD

- Updated ruff from 0.13.1 to 0.14.0 with Python 3.13 target
- Updated GitHub Actions: softprops/action-gh-release 2.3.3 → 2.4.1
- Updated stefanzweifel/git-auto-commit-action 6.0.1 → 7.0.0
- Python version in CI upgraded from 3.11 to 3.13

### ⚠️ Breaking Changes

- **Requires Home Assistant 2025.10.0 or newer**
- **Requires Python 3.13.2 or newer** (managed by Home Assistant)

**Full Release Notes:** [docs/releases/v0.5.0.md](docs/releases/v0.5.0.md)

**Full Changelog:** [v0.4.2...v0.5.0](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v0.4.2...v0.5.0)

______________________________________________________________________

## [0.5.0-beta.1] - 2025-10-12

⚠️ **This is a BETA release** - Please test thoroughly before using in production

Beta release aligning ha-sinapsi-alfa with critical fixes and improvements from ha-abb-powerone-pvi-sunspec v4.1.5.

### 🐛 Critical Bug Fixes

- **Fixed Sensor Availability** - Sensors now properly show as "unavailable" when device is offline
- **Fixed Resource Leak** - Integration unload now only cleans up resources when platform unload succeeds
- **Added Connection Health Tracking** - Better error recovery and diagnostics

### ✨ Code Quality Improvements

- Standardized logging with centralized helpers
- Enhanced error handling with custom exception classes
- Improved validation (MAX_SCAN_INTERVAL, port validation, vol.Clamp)
- Code modernization with @callback decorators

### 📦 Files Modified

- helpers.py, const.py, api.py, `__init__.py`, sensor.py, coordinator.py, config_flow.py, manifest.json

### ✅ Preserved Features

All Sinapsi-specific features remain unchanged: Modbus addresses, Italian sensor names, special value handling,
calculated sensors.

**Full Release Notes:** [docs/releases/v0.5.0-beta.1.md](docs/releases/v0.5.0-beta.1.md)

**Full Changelog:** [v0.4.2...v0.5.0-beta.1](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v0.4.2...v0.5.0-beta.1)

______________________________________________________________________

## [0.4.2] - 2025-09-22

Stable release with pymodbus 3.11.1 compatibility and improved MAC address detection.

### 🚀 Features & Improvements

- **Updated pymodbus to 3.11.1** - Ensures compatibility with Home Assistant 2025.9.x and later
- **Improved network MAC address detection** - Enhanced getmac functionality for better device identification

### 🧹 Code Quality

- Applied style fixes using ruff linter
- Removed Claude settings from version control

### 📦 Dependencies

- pymodbus: Updated to 3.11.1
- ruff: Updated to 0.13.1
- actions/setup-python: 5.6.0 → 6.0.0
- actions/checkout: 4.2.2 → 5.0.0
- softprops/action-gh-release: 2.3.2 → 2.3.3

### ⚠️ Requirements

- **Minimum Home Assistant version: 2025.9.0**

**Full Release Notes:** [docs/releases/v0.4.2.md](docs/releases/v0.4.2.md)

**Full Changelog:** [v0.4.1...v0.4.2](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/v0.4.1...v0.4.2)

______________________________________________________________________

[0.4.2]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v0.4.2
[0.5.0]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v0.5.0
[1.2.11]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.11
[1.2.10]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.10
[0.5.0-beta.1]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v0.5.0-beta.1
[1.0.0]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.0.0
[1.0.0-beta.1]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.0.0-beta.1
[1.0.0-beta.2]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.0.0-beta.2
[1.0.0-beta.3]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.0.0-beta.3
[1.0.0-beta.4]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.0.0-beta.4
[1.0.1]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.0.1
[1.1.0]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.0
[1.1.1]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.1
[1.1.10]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.10
[1.1.11]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.11
[1.1.11-beta.1]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.11-beta.1
[1.1.11-beta.2]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.11-beta.2
[1.1.12-beta.1]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.12-beta.1
[1.1.2]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.2
[1.1.3]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.3
[1.1.4]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.4
[1.1.5]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.5
[1.1.6]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.6
[1.1.7]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.7
[1.1.8]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.8
[1.1.9]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.1.9
[1.2.0]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.0
[1.2.1]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.1
[1.2.2]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.2
[1.2.3]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.3
[1.2.4]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.4
[1.2.7]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.7
[1.2.6]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.6
[1.2.5]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.5
[1.2.8]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.8
[1.2.9]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.9
[1.2.12]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.12
[1.2.13-beta.1]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.13-beta.1
[1.2.13-beta.2]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.13-beta.2
[1.2.13-beta.3]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.13-beta.3
[1.2.13-beta.4]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.13-beta.4
[1.2.13-beta.5]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.13-beta.5
[1.2.13-beta.6]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.13-beta.6
[1.2.13-beta.7]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.2.13-beta.7
[1.13.0]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.13.0
[1.13.1]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.13.1
[1.13.2]: https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/v1.13.2
