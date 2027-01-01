# Claude Code Development Guidelines

## Critical Initial Steps

> **MANDATORY: At the START of EVERY session, you MUST read this entire CLAUDE.md file.**
>
> This file contains project-specific directives, workflows, and patterns that override default behavior.
> Failure to read this file results in violations of mandatory workflows (e.g., missing release documentation),
> duplicated effort, and broken architectural patterns.

**At every session start, you MUST:**

1. **Read this entire CLAUDE.md file** for project context and mandatory procedures
2. Review recent git commits to understand changes (`git log --oneline -10`)
3. Run `git status` to see uncommitted work

**Key mandatory workflows documented here:**

- Release documentation (CHANGELOG.md + docs/releases/)
- Version bumping (manifest.json + const.py)
- Logging patterns (helpers.py functions)
- Error handling (custom exceptions)
- Code quality checks (ruff, ty)

## ⚠️ Editing rules for this file

This CLAUDE.md has two zones, bounded by HTML comment markers containing the
strings `BEGIN SHARED:repo-sync` and `END SHARED:repo-sync` (grep the file to
find their exact positions):

- **Outside the markers**: integration-specific. Edit freely.
- **Between the markers**: auto-generated from `ha-integration-template` via
  `repo-sync.py`. Edits there get overwritten on the next sync. To change
  shared guidance, edit `templates/markers/CLAUDE_SHARED.md.j2` upstream and
  re-sync downstream.

> **Note**: The marker names above are deliberately not written with the full
> `<!-- … -->` HTML syntax. `repo-sync.py` matches that literal pattern when
> deciding where to inject SHARED content, so quoting it here would cause the
> injector to confuse this prose for an actual marker and break the file. See
> the marker injection code in `repo-sync.py::inject_markers` for the regex.

**Before adding generic workflow guidance to this file** (lint commands, release
process, pre-commit invocations, anything that would apply to every integration):

1. Check the SHARED block first.
1. If similar guidance already lives there, do not duplicate it here — refer to
   the SHARED block instead.
1. If it doesn't yet, promote it to `CLAUDE_SHARED.md.j2` in the template repo
   and re-sync. Do not write it as a one-off in this file.

This rule prevents drift between integration-specific copies and the template
source of truth (the kind of drift that, for example, caused `uvx pre-commit`
mentions to survive a template-side change to plain `pre-commit`).

### CI Workflow Status and Logs (Use `gh` CLI)

> **IMPORTANT**: Always use `gh` CLI for CI workflow status and logs - it's more efficient than GitHub MCP.

The project has 3 CI workflows: **Lint**, **Tests**, and **Validate**.

**List recent workflow runs:**

```bash
gh run list --repo alexdelprete/ha-sinapsi-alfa --limit 5
```

**Get workflow status for a specific run:**

```bash
gh run view <run_id> --repo alexdelprete/ha-sinapsi-alfa
```

**Get test coverage from Tests workflow logs:**

```bash
gh run view <run_id> --repo alexdelprete/ha-sinapsi-alfa --log 2>&1 | findstr "TOTAL"
```

**Example output:**

```text
TOTAL                                 851      5    190     16    98%
```

The coverage percentage is the last column (98% in this example).

**Quick one-liner to get latest Tests run coverage:**

```bash
# Get latest Tests run ID and fetch coverage
gh run list --repo alexdelprete/ha-sinapsi-alfa --limit 5 | findstr Tests
# Then use the run ID from the output
gh run view <run_id> --repo alexdelprete/ha-sinapsi-alfa --log 2>&1 | findstr "TOTAL"
```

## Project Overview

This is a Home Assistant custom integration for **Sinapsi Alfa** energy monitoring devices using Modbus TCP protocol.
The Alfa device monitors power/energy consumption and photovoltaic production directly from the energy provider's
OpenMeter 2.0.

This integration is based on and aligned with
[ha-abb-powerone-pvi-sunspec](https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec),
sharing similar architecture and code quality standards.

## Code Architecture

### Core Components

1. **`__init__.py`** - Integration lifecycle management

   - `async_setup_entry()` - Initialize coordinator and platforms
   - `async_unload_entry()` - Clean shutdown and resource cleanup
   - `async_migrate_entry()` - Config migration logic
   - Uses `runtime_data` for storing coordinator and update listener

1. **`api.py`** - Modbus TCP communication layer (using ModbusLink)

   - `SinapsiAlfaAPI` class handles all Modbus operations
   - Uses `AsyncModbusClient` and `AsyncTcpTransport` from ModbusLink
   - Reads device-specific registers (power, energy, time band data)
   - Implements connection management and timeout handling
   - Custom exception handling: `SinapsiConnectionError`, `SinapsiModbusError`

1. **`coordinator.py`** - Data update coordination

   - `SinapsiAlfaCoordinator` manages polling cycles
   - Handles data refresh from API
   - Error handling and retry logic
   - Enforces MAX_SCAN_INTERVAL constraints

1. **`config_flow.py`** - UI configuration (VERSION = 2)

   - ConfigFlow for initial setup (stores data + options separately)
   - OptionsFlowWithReload for runtime options (scan_interval, timeout) - auto-reloads
   - Reconfigure flow for connection settings (name, host, port, skip_mac_detection)
   - Uses `vol.Clamp()` for better UX
   - Uses `async_update_reload_and_abort()` for reconfigure

1. **`sensor.py`** - Entity platform

   - Creates 24 sensor entities from coordinator data
   - Includes 4 calculated sensors (potenza_consumata, potenza_auto_consumata, energia_consumata, energia_auto_consumata)
   - Italian sensor names for local market
   - Proper availability tracking

## Sinapsi-Specific Features

### Device Constants

```python
MANUFACTURER = "Sinapsi"
MODEL = "Alfa"
DEFAULT_PORT = 502
DEFAULT_DEVICE_ID = 1
```

### Modbus Registers

The integration reads from specific Modbus addresses:

- Power readings: addresses 2, 9, 12, 19, 921
- Energy readings: addresses 5, 15, 924
- Daily energy by time band: F1-F6 (addresses 30-64)
- Time band info: address 203
- Event data: addresses 780, 782

### Special Value Handling

```python
INVALID_DISTACCO_VALUE = 65535  # Invalid disconnect timer value
MAX_EVENT_VALUE = 4294967294     # Maximum event timestamp value
```

### Calculated Sensors

The integration provides 4 calculated sensors derived from device readings:

- **Potenza Consumata**: Total power consumed (Prelevata + Prodotta - Immessa)
- **Potenza Auto Consumata**: Self-consumed PV power (Prodotta - Immessa)
- **Energia Consumata**: Total energy consumed (Prelevata + Prodotta - Immessa)
- **Energia Auto Consumata**: Self-consumed PV energy (Prodotta - Immessa)

**Synchronized energy calculation**: Energy sensors use a sync mechanism to prevent
over-counting caused by the Alfa firmware updating registers asynchronously.
See `docs/analysis/energy-oscillation-fix.md` and the "Calculated Sensor Formulas" section for details.

### Italian Sensor Names

All sensors use Italian names for the local market:

- "Potenza Prelevata" (Power Drawn)
- "Potenza Immessa" (Power Fed)
- "Potenza Prodotta" (Power Produced)
- "Energia Prelevata" (Energy Drawn)
- "Energia Immessa" (Energy Fed)
- "Energia Prodotta" (Energy Produced)
- "Fascia Oraria Attuale" (Current Time Band)
- "Tempo Residuo Distacco" (Disconnect Timer)
- "Data Evento" (Event Date)

## Important Patterns

### Error Handling

- Use custom exceptions: `SinapsiConnectionError`, `SinapsiModbusError`
- Helper functions in `api.py` for consistent error handling
- Raise exceptions instead of returning `False` for proper availability tracking

### Logging

- Use centralized logging helpers from `helpers.py`:
  - `log_debug(logger, context, message, **kwargs)`
  - `log_info(logger, context, message, **kwargs)`
  - `log_warning(logger, context, message, **kwargs)`
  - `log_error(logger, context, message, **kwargs)`
- Never use f-strings in logger calls (use `%s` formatting)
- Always include context parameter (function name)
- Format: `(function_name) [key=value]: message`

### Logging Best Practices

**DataUpdateCoordinator:** Just raise `UpdateFailed`, don't manually log - HA handles logging automatically.

**ConfigEntryNotReady:** HA logs automatically, don't log manually.

This prevents log spam during extended outages.

### Async/Await

- All coordinator methods are async
- API methods use async/await properly
- Config entry methods follow HA conventions:
  - `add_update_listener()` - sync
  - `async_on_unload()` - sync (despite the name)
  - `async_forward_entry_setups()` - async
  - `async_unload_platforms()` - async

## Code Quality Standards

### Ruff Configuration

- Follow `pyproject.toml` ruff rules strictly (in `[tool.ruff]` section)
- Key rules:
  - A001: Don't shadow builtins
  - TRY300: Move return/break outside try blocks
  - TRY301: Abstract raise statements to helpers
  - RET505: Remove unnecessary else after return
  - G004: Use `%s` not f-strings in logging
  - SIM222: Correct boolean logic

### Type Hints

- Add type hints to all classes and instance variables
- Use modern type syntax where possible
- Config entry type alias: `type SinapsiAlfaConfigEntry = ConfigEntry[RuntimeData]`

### Project-Specific Release Steps

This project extends the shared release workflow with these specifics:

- **Step 1**: Create/update release notes in `docs/releases/vX.Y.Z.md`
- **Step 4**: Also run `ty check` in addition to standard linting
- **Step 5**: Use `commit-commands:commit` skill for staging and committing
- **Step 11**: Use `gh release create vX.Y.Z --title ... --notes-file docs/releases/vX.Y.Z.md`
- **Step 12**: GitHub Actions auto-uploads `sinapsi_alfa.zip` asset

### Project-Specific Release Checklist Additions

In addition to the shared release readiness checklist:

- **Release notes file** (`docs/releases/vX.Y.Z.md`) must be created
- **Download badge** (MANDATORY) at top of every release note file
- Include ALL changes since last stable release
- Review commits: `git log vPREV..HEAD`

### Release Readiness Report (Before Tag and Release)

> **⛔ MANDATORY: When user commands "tag and release", display the Release Readiness Report (RRR).**
>
> This report gives the user visibility into CI status and test coverage before creating the release.

**Before creating the tag, check CI workflows and display:**

```markdown
## Release Readiness Report (RRR)

| Check | Status | Details |
|-------|--------|---------|
| **Lint** | ✅ success | 2026-01-16 |
| **Tests** | ✅ success | 2026-01-16 |
| **Validate** | ✅ success | 2026-01-16 |
| **Test Coverage** | ✅ 98% | Minimum required: 97% |
| **Version** | 1.2.7 | manifest.json + const.py |
| **Working Tree** | ✅ Clean | No uncommitted changes |

All checks passed. Ready for release when you decide.
```

**Test Coverage Requirement:**

> **⚠️ CRITICAL: Test coverage MUST be at minimum 97%.**
> If coverage drops below 97%, flag it as ❌ and do not proceed with release until fixed.

**How to get test coverage:**

1. Get the Tests workflow run ID from `mcp__GitHub_MCP_Remote__actions_list`
2. Run: `gh run view <run_id> --repo alexdelprete/ha-sinapsi-alfa --log 2>&1 | grep "TOTAL"`
3. Parse the percentage from the output (last column)

**If CI is still running:**

```markdown
## Release Readiness Report (RRR)

| Check | Status | Details |
|-------|--------|---------|
| **Lint** | ⏳ in_progress | Started 2026-01-16 |
| **Tests** | ⏳ queued | Waiting... |
| **Validate** | ⏳ in_progress | Started 2026-01-16 |

CI workflows still running. Check back in 1-2 minutes.
```

### Issue References in Release Notes

When a release addresses a specific GitHub issue:

- Reference the issue number, but **NEVER use a GitHub closing keyword** —
  `close`/`closes`/`closed`, `fix`/`fixes`/`fixed`, `resolve`/`resolves`/`resolved`
  followed by `#N` — anywhere in commit messages, release notes, the GitHub release
  body, or PR descriptions. Those keywords auto-close the issue when the commit lands
  on the default branch. Use a neutral phrase instead: "Reported in #178",
  "Addresses #178", "Refs #178".
- Thank the user who opened the issue by name and GitHub handle
- **NEVER close the issue** - the user will do it manually

### After Publishing

1. Immediately bump to next version
1. Create new release notes file for next version
1. Mark previous version's documentation as frozen

### Release Documentation Structure

The project follows industry best practices for release documentation:

#### Stable/Official Release Notes (e.g., v0.5.0)

- **Scope**: ALL changes since previous stable release
- **Example**: v0.5.0 includes everything since v0.4.2
- **Purpose**: Complete picture for users upgrading from last stable
- **Sections**: Comprehensive - all fixes, features, breaking changes, dependencies

#### Beta Release Notes (e.g., v0.5.0-beta.1)

- **Scope**: Only incremental changes in this beta
- **Example**: v0.5.0-beta.2 shows only what's new since beta.1
- **Purpose**: Help beta testers focus on what to test
- **Sections**: Incremental - new fixes, new features, testing focus

### Documentation Files

- **`CHANGELOG.md`** (root) - Quick overview of all releases based on Keep a Changelog format
- **`docs/releases/`** - Detailed release notes (one file per version)
- **`docs/releases/README.md`** - Release directory guide and templates

## Configuration Parameters

Following HA best practices, configuration is split between `data` (initial config) and `options` (runtime tuning):

### Stored in `config_entry.data` (changed via Reconfigure flow)

- `name` - Device name (used for sensor prefix)
- `host` - IP/hostname of Alfa device
- `port` - TCP port (default: 502)
- `skip_mac_detection` - Use host-based ID instead of MAC (default: false)

### Stored in `config_entry.options` (changed via Options flow)

- `scan_interval` - Polling frequency (default: 60s, range: 30-600)
- `timeout` - Connection timeout in seconds (default: 10s, range: 5-60)

### Config Entry Migration

Version 1 → 2 migration moves `scan_interval` and `timeout` from `data` to `options`.
The `async_migrate_entry()` function in `__init__.py` handles this automatically for existing installations.

## Entity Unique IDs

- Sensors: `{mac_address}_{sensor_key}` (e.g., "AA:BB:CC:DD:EE:FF_potenza_prelevata")
- Device identifier: `(DOMAIN, mac_address)`
- MAC address from device is used for all identifiers
- Changing host/IP does not affect entity IDs or historical data

## Modbus Register Types

- `uint16` - Single 16-bit register (power, time band, timer)
- `uint32` - Two consecutive registers (energy totals, event date)
- `calcolato` - Calculated from other sensors (not read from device)

## Dependencies

- Home Assistant core (>= 2025.10.0)
- `modbuslink>=1.5.1` - Modern Modbus TCP client library (native async, granular timeouts)
- `getmac>=0.9.5` - MAC address detection
- Compatible with Python 3.13+

### Dependency Update Checklist

**Before updating any dependency version in `manifest.json`:**

1. Verify the new version exists on PyPI: `https://pypi.org/project/PACKAGE_NAME/`
1. Check release notes for breaking changes
1. Test locally if possible

> **⚠️ IMPORTANT**: Always verify PyPI availability before committing dependency updates. We've had issues where
> upstream maintainers created GitHub releases but forgot to publish to PyPI, breaking our integration for users.

### Note on ModbusLink

As of v1.0.0, this integration uses [ModbusLink](https://github.com/Miraitowa-la/ModbusLink) instead of pymodbus:

- **Modern async API**: Native asyncio with context manager support
- **Cleaner code**: No need for separate payload decoder classes
- **Direct register access**: `read_holding_registers()` returns `List[int]` directly
- **Built-in error handling**: Exceptions raised automatically on errors
- **Configurable language**: Use `set_language(Language.EN)` for English-only logs AND errors

**Documentation Tip**: ModbusLink docs are best viewed in the repository:
[https://github.com/Miraitowa-la/ModbusLink/tree/master/docs/en](https://github.com/Miraitowa-la/ModbusLink/tree/master/docs/en)

See `docs/analysis/modbuslink-migration-analysis.md` for detailed migration documentation.

### Upstream Issues (Resolved)

All previously tracked ModbusLink issues have been resolved:

- **[#3](https://github.com/Miraitowa-la/ModbusLink/issues/3)** (v1.4.0) - Native `read_uint32()` etc. added.
  Not applicable: our batch read approach (5 reads vs 20 individual) is more efficient.
- **[#4](https://github.com/Miraitowa-la/ModbusLink/issues/4)** (v1.4.0) - Concurrent async safety fixed with
  locks. Not applicable: the Alfa device doesn't support parallel Modbus connections.
- **[#5](https://github.com/Miraitowa-la/ModbusLink/issues/5)** (v1.4.2/v1.5.0) - TCP `flush()` added in v1.4.2
  (already used by our `_flush_buffer()`). v1.5.0 extended flush to RTU/ASCII (not applicable, we use TCP).
- **[#6](https://github.com/Miraitowa-la/ModbusLink/issues/6)** (v1.5.1) - `connection_timeout` parameter added.
  Integrated in v1.2.13.

## Key Files to Review

- `const.py` - Constants, sensor definitions, and validation rules
- `helpers.py` - Shared utilities and logging helpers
- `api.py` - ModbusLink communication and device-specific logic
- `sensor.py` - Sensor entities including calculated sensors
- `CHANGELOG.md` - Release history overview
- `docs/releases/` - Detailed release notes
- `docs/releases/README.md` - Release documentation guidelines
- `docs/analysis/modbuslink-migration-analysis.md` - ModbusLink migration documentation
- `docs/analysis/energy-oscillation-fix.md` - Energy oscillation root cause and fix

## Sinapsi-Specific Considerations

### Sensor Count

- **Total**: 24 sensors
  - 20 sensors from Modbus registers
  - 4 calculated sensors

### Calculated Sensor Formulas

```python
# Power calculations (always calculated immediately — MEASUREMENT state class)
potenza_consumata = potenza_prelevata + potenza_prodotta - potenza_immessa
potenza_auto_consumata = potenza_prodotta - potenza_immessa

# Energy calculations (synchronized — TOTAL_INCREASING state class)
energia_consumata = energia_prelevata + energia_prodotta - energia_immessa
energia_auto_consumata = energia_prodotta - energia_immessa
```

### Alfa Firmware Register Update Behavior

The Alfa device updates `energia_prodotta` and `energia_immessa` registers on a ~15-minute
internal cycle. **Prodotta always updates ~1 minute before immessa.** With our 60s polling,
this causes the two values to appear on alternating polls:

- **Poll N**: `energia_prodotta` is new, `energia_immessa` is stale
- **Poll N+1**: `energia_immessa` catches up, `energia_prodotta` unchanged

Calculating `prodotta - immessa` when only one has updated produces a temporary spike/dip.
HA's `TOTAL_INCREASING` state class treats each dip as a meter reset, causing **double-counting**
(~264% over-count on daily self-consumption).

**Fix (synchronized calculation with timeout fallback):**

- Energy sensors are only recalculated when **both** base sensors have changed since the last calculation
- A time-based timeout of `SYNC_TIMEOUT_SECONDS` (120s) allows calculation when only one sensor
  is changing (e.g., no-export periods where immessa stays constant — no oscillation risk)
- Power sensors (`MEASUREMENT`) are always calculated immediately (no accumulation issue)
- Tracking state: `_last_calc_prodotta`, `_last_calc_immessa`, `_first_unsync_time` in `api.py`

See `docs/analysis/energy-oscillation-fix.md` for the full investigation and data analysis.

### Time Band Sensors (F1-F6)

- Italian electricity pricing uses 6 time bands (fasce orarie)
- Daily energy readings per time band (12 sensors total: 6 prelevata + 6 immessa)
- Current time band sensor shows which band is active

### Special Values

- Disconnect timer: Show only if not INVALID_DISTACCO_VALUE (65535)
- Event date: Show only if not MAX_EVENT_VALUE (4294967294)

## Markdown Standards

Follow pymarkdown rules (configured in `pyproject.toml` under `[tool.pymarkdown]`):

- Line length 120 characters (MD013)
- Unique heading names (MD024: siblings_only for CHANGELOG format)
- Consistent bold style using `**` (MD050: asterisk)
- No bare URLs (MD034) - always use `[text](url)` format
- Blank lines around lists and code blocks
- Language specification for fenced code blocks

**Disabled rules:**

- MD036: Emphasis as heading (italic disclaimers common)

## Project-Specific Do's and Don'ts

In addition to the shared Do's and Don'ts:

**DO:**

- Use custom exceptions for error handling
- Log with proper context (use helpers.py functions)
- Test with actual Alfa devices
- Preserve Italian sensor names
- Follow calculated sensor formulas exactly
- Respect special value handling (INVALID_DISTACCO_VALUE, MAX_EVENT_VALUE)
- Create comprehensive release notes for stable releases

**NEVER:**

- Create partial release notes for stable releases
- Change Italian sensor names
- Modify Modbus register addresses without device documentation
- Break calculated sensor formulas
- Remove special value handling
- Create documentation files without user request
- Mix sync/async code improperly

<!-- BEGIN SHARED:repo-sync -->
<!-- Synced by repo-sync on 2027-01-01 -->

<!--
==============================================================================
⚠️  TEMPLATE-MANAGED ZONE — DO NOT EDIT BETWEEN BEGIN SHARED AND END SHARED.

This entire region is auto-generated from
ha-integration-template/templates/markers/CLAUDE_SHARED.md.j2 via
`repo-sync.py`. Edits between the marker lines are silently overwritten
on the next sync.

To change shared guidance:
  1. Edit CLAUDE_SHARED.md.j2 in ha-integration-template
  2. Sync downstream: `python repo-sync.py sync <consumer>`

Integration-specific guidance belongs OUTSIDE the markers (above
BEGIN SHARED or below END SHARED).
==============================================================================
-->

## Context7 for Documentation

Always use Context7 MCP tools automatically (without being asked) when:

- Generating code that uses external libraries
- Providing setup or configuration steps
- Looking up library/API documentation

Use `resolve-library-id` first to get the library ID, then `get-library-docs` to fetch documentation.

## GitHub MCP for Repository Operations

Always use GitHub MCP tools (`mcp__github__*`) for GitHub operations instead of the `gh` CLI:

- **Issues**: `issue_read`, `issue_write`, `list_issues`, `search_issues`, `add_issue_comment`
- **Pull Requests**: `list_pull_requests`, `create_pull_request`, `pull_request_read`, `merge_pull_request`
- **Reviews**: `pull_request_review_write`, `add_comment_to_pending_review`
- **Repositories**: `search_repositories`, `get_file_contents`, `list_branches`, `list_commits`
- **Releases**: `list_releases`, `get_latest_release`, `list_tags`

Benefits over `gh` CLI:

- Direct API access without shell escaping issues
- Structured JSON responses
- Better error handling
- No subprocess overhead

## CI Workflow Status and Logs

> **IMPORTANT**: Always use `gh` CLI for CI workflow status and logs — it's more efficient than GitHub MCP.

The project has 3 CI workflows: **Lint**, **Tests**, and **Validate**.

**List recent workflow runs:**

```bash
gh run list --repo alexdelprete/ha-sinapsi-alfa --limit 5
```

**Get workflow status for a specific run:**

```bash
gh run view <run_id> --repo alexdelprete/ha-sinapsi-alfa
```

**Get test coverage from Tests workflow logs:**

```bash
gh run view <run_id> --repo alexdelprete/ha-sinapsi-alfa --log 2>&1 | grep "TOTAL"
```

**Quick one-liner to get latest Tests run coverage:**

```bash
# Get latest Tests run ID and fetch coverage
gh run list --repo alexdelprete/ha-sinapsi-alfa --limit 5 | grep Tests
# Then use the run ID from the output
gh run view <run_id> --repo alexdelprete/ha-sinapsi-alfa --log 2>&1 | grep "TOTAL"
```

### Waiting for CI and Pull Requests

> **Never wait with `sleep` loops that poll `gh run list` or `gh pr view`.** They overshoot, and a
> filter that silently matches nothing (a short SHA passed to `gh run list --commit`, which needs the
> full SHA) makes them sleep long after the work is done. Run every wait as a background command so
> its exit is the notification: no `sleep`, no timers.

**A pull request** (merged or closed, checks finished, new push): use `gh event listen` first.

```bash
# Merged, closed, reopened, ready for review or converted to draft
gh event listen --resource https://github.com/alexdelprete/ha-sinapsi-alfa/pull/<n> \
  --event com.github.pull_request.state.changed.v1
# One check suite (one CI workflow) on the head commit finished
gh event listen --resource https://github.com/alexdelprete/ha-sinapsi-alfa/pull/<n> \
  --event com.github.pull_request.check_suite.status.changed.v1
```

- Earlier events are not replayed: once it prints that it is attached, read the PR's current state
  once, since the change may already have happened.
- Every CI workflow is its own check suite and sends its own event: after each one, re-read
  `gh pr checks <n>` to know whether all checks are done.

If event subscriptions are not enabled on the account (`HTTP 403: Event subscriptions are not
enabled for this account`), fall back to watching the PR's checks (every check, including statuses
that are not workflow runs, such as `codecov/patch`), then read its state once:

```bash
gh pr checks <n> --repo alexdelprete/ha-sinapsi-alfa --watch --fail-fast
gh pr view <n> --repo alexdelprete/ha-sinapsi-alfa --json state,mergedAt
```

**One workflow run not tied to a pull request** (push to the default branch, release, schedule,
manual dispatch): `gh event listen` cannot watch it (pull requests only), so:

```bash
gh run list --repo alexdelprete/ha-sinapsi-alfa --workflow <file> --limit 1   # run ID, once
gh run watch <run_id> --repo alexdelprete/ha-sinapsi-alfa --exit-status
```

## Coding Standards

### Data Storage Pattern

**DO use `runtime_data`** (modern pattern):

```python
entry.runtime_data = MyData(device_name=name)
```

**DO NOT use `hass.data[DOMAIN]`** (deprecated pattern)

### Translations (Custom Integrations)

Per [HA contributor docs](https://contributors.home-assistant.io/docs/internationalization/custom_integration/):

- **DO use `translations/en.json`** as the source of truth for English strings
- **DO NOT create `strings.json`** — it is a Core-only build-time feature and is ignored by custom integrations
- All translation files go in `translations/<lang>.json` (e.g., `en.json`, `de.json`, `it.json`)

### Logging

Use structured logging:

```python
_LOGGER.debug("Sensor %s subscribed to %s", key, topic)
```

**DO NOT** use f-strings in logger calls (deferred formatting is more efficient)

Use centralized logging helpers from `helpers.py` when available:

- `log_debug(logger, context, message, **kwargs)`
- `log_info(logger, context, message, **kwargs)`
- `log_warning(logger, context, message, **kwargs)`
- `log_error(logger, context, message, **kwargs)`

Always include context parameter (function name). Format: `(function_name) [key=value]: message`

**Never log manually what HA logs automatically:**

- **DataUpdateCoordinator**: raise, never log. `UpdateFailedUnreachable` (HA 2026.12, a subclass of
  `UpdateFailed`) when the device or service cannot be reached: HA logs the first failure once at
  `info`, as the `log-when-unavailable` quality scale rule asks. Plain `UpdateFailed` logs it at
  `error`: keep it for failures that are not an outage (bad data, refused request, unexpected
  exception). On a floor below 2026.12 only `UpdateFailed` exists
- **ConfigEntryNotReady**: HA logs automatically — don't log manually
- This prevents log spam during extended outages

### Error Handling

- Use custom exceptions (not `return False`) for proper entity availability tracking
- Raise exceptions in the API layer and let the coordinator handle retries
- Define integration-specific exceptions (e.g., `ConnectionError`, `DataError`)

### Type Hints

Always use type hints for function signatures.

### Async/Await Conventions

- All coordinator methods are async
- API methods use async/await properly
- Config entry methods follow HA conventions:
  - `async_setup_entry()` / `async_unload_entry()` return `None` and signal failure by raising
    a `ConfigEntry*` exception (core rule since 2026.11; a `return False` still works for custom
    integrations but becomes a generic `ConfigEntryError`). Unload with
    `async_unload_platforms_or_raise()`. Tests patch `async_setup_entry` with `return_value=None`
  - `async_on_unload()` — sync (despite the name)
  - `async_forward_entry_setups()` — async
- Never use blocking calls in async context

## Configuration Best Practices

Following HA best practices, configuration is split between `data` (initial config) and `options` (runtime tuning):

### config_entry.data (changed via Reconfigure flow)

Connection and identity parameters: name, host, port, device ID, etc.

### config_entry.options (changed via Options flow)

Runtime tuning parameters: scan_interval, timeout, etc. Use `OptionsFlowWithReload` for auto-reload
and do **not** also register `entry.add_update_listener()`: a config entry update listener combined
with a reloading flow is deprecated since HA 2026.6 and raises `ValueError` from 2026.12. Either the
flow reloads the entry, or a listener does, never both.

### Config Flow Patterns

- Schemas use `probatio` (Home Assistant's validation engine since 2026.9, `import probatio`, no alias,
  as in core). `import voluptuous as vol` still runs through a runtime alias, but on HA 2026.11 `ty`
  rejects a voluptuous `Schema` as `data_schema`, and repair flows return `RepairsFlowResult`
- Use `probatio.Clamp()` for numeric inputs with min/max bounds (better UX than validation errors)
- Use `async_update_reload_and_abort()` for reconfigure flows
- Pass `step_id` to every `async_show_form`, `async_show_menu`, `async_show_progress` and
  `async_external_step` result (deprecation warning since HA 2026.10, required in 2027.5)
- Shared abort reasons (`already_in_progress`, `single_instance_allowed`, `reauth_successful`,
  `reconfigure_successful`, the OAuth ones) are translated by core since HA 2026.10 **only when**
  the abort passes `translation_domain=HOMEASSISTANT_DOMAIN`; drop the key from
  `translations/en.json` in that case and keep it otherwise
- Implement config entry migration (`async_migrate_entry()`) when changing config schema versions
- Since HA 2027.1 options and reconfigure flows abort with `entry_not_migrated` (or `entry_disabled`)
  on an entry that was not set up and whose version differs from the flow's `VERSION` /
  `MINOR_VERSION`. Tests that start such a flow without setting the entry up must create
  `MockConfigEntry(version=..., minor_version=...)` with the flow's values (the defaults are 1 and 1)

## Entity and Device Patterns

### Device Registry

- Device identifier tuple: `(DOMAIN, unique_id)` where `unique_id` is MAC address, serial number, or similar
- `DeviceInfo` is a keyword-only dataclass since HA 2026.11: `DeviceInfo(identifiers=..., name=...)`,
  never a dict literal. Set manufacturer, model, sw_version and configuration_url
- Link a device to its hub with `via_device_id=<hub DeviceEntry.id>`; resolve the hub with
  `dr.async_get(hass).async_get_device_by_identifier((DOMAIN, hub_uid), entry.entry_id)`.
  Identifiers are unique per config entry only, so `async_get_device` (no entry id) and
  `via_device` (identifier tuple) are deprecated and removed in HA 2027.8
- Changing host/IP should not affect entity IDs or historical data

### Entity Unique IDs

- Sensor unique_id pattern: `{device_unique_id}_{sensor_key}`
- Use stable identifiers (MAC address, serial number) — not connection parameters (IP, hostname)
- Config entry type alias: `type MyConfigEntry = ConfigEntry[RuntimeData]`

### Entity Services

- Register entity services from the platform: `entity_platform.async_get_current_platform()
  .async_register_entity_service(name, schema, func)` (no `hass` argument). The module-level
  helper `homeassistant.helpers.service.async_register_platform_entity_service(hass, ...)` still
  takes `hass` as of 2026.11 and is for services registered outside a platform

### Platform Constants

- The `ATTR_*` and `SERVICE_*` constants of the entity platforms are deprecated since HA 2027.1
  (removed in 2028.2), in tests too. Use the platform's enums: `NumberService.SET_VALUE`,
  `NumberServiceArgument.VALUE`, `NumberEntityCapabilityAttribute.STEP`. For a key of your own data
  use a local constant, not the enum
- `CONN_CLASS_*` and `CONNECTION_CLASS` on a config flow do nothing since 2021.6 and the constants are
  removed in HA 2027.5: a config flow that still reads one then fails to import. Use `iot_class` in
  the manifest

### Manifest: Categories and Connectivity

- `categories` (one to three ids) and `connectivity` (every way the integration reaches its devices:
  `network`, `modbus`, `mqtt`, `bluetooth`, `infrared`, `cloud`, ...) feed the Marketplace filters. The
  known values are the keys of `integration_category` and `integration_connectivity` in core's
  `homeassistant/components/homeassistant/strings.json`; the HACS job fails on an unknown one.
  List the protocol, not the network under it (Modbus TCP is `modbus`). Keys stay alphabetical after
  `domain` and `name`

### Follow-ups Tied to the HA Floor

- When the floor reaches HA 2026.12: `UNDEFINED` and `UndefinedType` are deprecated there in favour
  of `Undefined` (`homeassistant.helpers.typing`), removal in 2027.12. No change before that

### Repair Issues

- Create issues with `config_entry_id=entry.entry_id` (HA 2026.11): they are deleted with the
  entry and shown on its page. Use `config_subentry_id` for subentries from 2026.12
- Keep issues in step with reality inside `with ir.async_refresh_issues(hass, DOMAIN, issue_ids=...,
  config_entry_id=...)`: on exit it deletes every issue of the set not created or kept in the
  block, so no paired `async_delete_issue`, and an issue that stays keeps the user's ignore flag
- A fixable issue needs `async_create_fix_flow()` in `repairs.py`; its flow returns
  `RepairsFlowResult`
- Diagnostics include the `translation_placeholders` and `data` of persistent issues, and
  `TO_REDACT` does not apply to them. List the sensitive keys (host, topic, serial number) in
  `ISSUE_KEYS_TO_REDACT` in `diagnostics.py` (read by HA 2027.1, ignored by older releases)

## Python Version & HA Baseline

These repos are standardized on the **Python 3.14+** toolchain:

- `pyproject.toml`: `requires-python = ">=3.14.2"` (matches Home Assistant
  core's own floor)
- `[tool.ruff]`: `target-version = "py314"`
- Minimum supported Home Assistant core: **2026.11.0** (per repo, in
  `.repo-sync.yaml`; `hacs.json` is rendered from the same value, so Marketplace users
  on older HA don't see updates). The scaffold starts at 2026.12.0, the release that
  brought `UpdateFailedUnreachable`; 2026.11.0 brought `async_unload_platforms_or_raise`,
  `DeviceInfo` as a dataclass, issues bound to a config entry and the
  `async_entity_id_changed` hook. Raise a consumer's floor when adopting those. Tests always run on the fleet-pinned `pytest-homeassistant`
  release, not on the floor.
- `.python-version`: the exact Python Home Assistant core pins for that
  `pytest-homeassistant` release. The template follows both automatically (daily
  `follow-ha.yml`, merged after the fleet tests pass, then propagated); never edit either
  by hand in a consumer. A Python minor bump (3.14 to 3.15) is a fleet migration done by
  hand in the template.
- Workflow runners: every synced workflow runs on the `ubuntu-NN.NN` label Home Assistant
  core's CI uses for that release (never `ubuntu-latest`), followed by the same daily job.
- Actions in synced workflows are pinned to commit SHAs (`@<sha> # v7.0.1`) and kept current
  by the template; Dependabot here ignores them. In workflows this repo owns, sync rewrites only
  the `uses:` lines of those same actions (to the template's pin) and `runs-on: ubuntu-...` labels
  (to the fleet runner); every other action there stays with Dependabot, pinned to a SHA too.
- zizmor (workflow security audit) runs on every workflow, synced or repo-owned, in the pre-commit
  hook and the Lint job, at the version Home Assistant core pins. Fix findings in synced workflows in
  the template, findings in repo-owned workflows here.

**Implication for source code**: code in these repos may use 3.14-only
syntax (e.g. PEP 758's parenthesis-free `except A, B:`) and is **not**
backwards-compatible with Python 3.13. Ruff with `target-version = "py314"`
will actively *rewrite* `except (A, B):` into the parenthesis-free form —
which is a SyntaxError on Python 3.13. If a contributor's toolchain
regresses to 3.13, expect lint-fixes from these repos to fail to parse
locally until the toolchain is re-aligned.

## Dependencies Best Practices

### Dependency Update Checklist

**Before updating any dependency version in `manifest.json`:**

1. Verify the new version exists on PyPI: `https://pypi.org/project/PACKAGE_NAME/`
1. Check release notes for breaking changes
1. Test locally if possible

> **WARNING**: Always verify PyPI availability before committing dependency updates. Upstream maintainers
> sometimes create GitHub releases but forget to publish to PyPI, breaking the integration for users.

## Git Workflow

### Commit Messages

Use conventional commits with Claude attribution:

```text
feat(api): implement new feature

[Description]

Co-Authored-By: Claude <noreply@anthropic.com>
```

> **NEVER put a GitHub issue-closing keyword in a commit message.**
> `close`/`closes`/`closed`, `fix`/`fixes`/`fixed`, `resolve`/`resolves`/`resolved`
> followed by `#N` auto-close that issue the moment the commit lands on the default
> branch. Reference issues with a neutral phrase only — "Refs #N", "Reported in #N",
> "Addresses #N". Issues are closed manually by the user, never by automation.

### Branch Strategy

- Default branch (`main` or `master`) = next release
- Create tags for releases
- Use pre-release flag for beta versions

## Pre-Commit Configuration

Linting tools and settings are defined in `.pre-commit-config.yaml`:

| Hook        | Tool                           | Purpose                      |
| ----------- | ------------------------------ | ---------------------------- |
| ruff        | `uvx ruff@X check --no-fix`    | Python linting               |
| ruff-format | `uvx ruff@X format --check`    | Python formatting            |
| jsonlint    | `uvx --from demjson3 jsonlint` | JSON validation              |
| yamllint    | `uvx yamllint@X -d "{...}"`    | YAML linting (inline config) |
| pymarkdown  | `uvx --from pymarkdownlnt==X pymarkdown scan` | Markdown linting |
| zizmor      | `uvx zizmor@X --offline --min-severity low` | Workflow security audit (every workflow) |
| ty          | `uvx ty@X check --python "$(which python)"` | Type checking (needs the venv's HA) |

All hooks use `language: system` with `verbose: true` for visibility, and every tool
runs through `uvx` at the exact release CI uses (`[tool.repo-sync.tool-versions]` in the template
repo's `pyproject.toml`: ruff 0.17.5, ty 0.0.82,
yamllint 1.38.0, pymarkdownlnt 0.9.39,
zizmor 1.32.0). ruff and zizmor follow the versions Home Assistant core pins,
moved by the template's daily `follow-ha.yml` after every integration's tests and lint pass on them;
ty and pymarkdownlnt are bumped by hand there after a fleet-wide dry run.
Template changes reach this repo as signed `repo-sync/propagate` pull requests opened by the
template's `propagate.yml`; they auto-merge once the required checks pass. Do not edit those
files by hand: change the template and let it propagate.
ty and ruff are pre-1.0 / fast-moving and add rules between releases; unpinned they
turn CI red on code that passes locally. The dev extra and the dependency groups in
`pyproject.toml` are rendered into the shared block from the same pins (integration-specific
packages come from `dev_extra_requirements` in `.repo-sync.yaml`), so the venv copies of ruff
and ty that serve the VS Code extensions match CI too; dependabot ignores them.
An exact (`==`) pin in `dev_extra_requirements` follows Home Assistant's own pin of that package,
so the tests run against what Home Assistant ships: Dependabot ignores it, and the template's
daily conflicts check opens an issue here when it differs (change it in `.repo-sync.yaml`, never
in `pyproject.toml`, which sync rewrites). A range (`>=`, `~=`) stays with Dependabot.
`pytest-homeassistant` (the test package Home Assistant core publishes with every release) is
pinned fleet-wide to 2026.12.4; it pins `homeassistant` to that
same release, and ty reads the types Home Assistant ships (`py.typed`; `homeassistant-stubs` is
deprecated), so the type check and the tests see the same Home Assistant.

## Pre-Commit Checks (MANDATORY)

> **CRITICAL: ALWAYS run pre-commit checks before ANY git commit.**
> This is a hard rule - no exceptions. Never commit without passing all checks.

```bash
pre-commit run --all-files
```

> Use `pre-commit` directly, **not** `uvx pre-commit`. The `ty` hook
> resolves the interpreter at runtime via `$(which python)` to match the
> devcontainer venv. `uvx` would provision its own ephemeral Python 3.14
> first on PATH, and that env doesn't have Home Assistant installed —
> `ty` would false-fail with unresolved-import errors even though the
> code is fine. The git commit hook and CI's lint workflow already use
> the venv-installed `pre-commit`, so plain `pre-commit run` matches
> their behavior exactly.

Or run individual tools:

```bash
# Python formatting and linting
ruff format .
ruff check . --fix

# Markdown linting (same pinned release as the hook and CI)
uvx --from pymarkdownlnt==0.9.39 pymarkdown --config .pymarkdownlint.json scan .
```

All checks must pass before committing. This applies to ALL commits, not just releases.

### Windows Shell Notes

When running shell commands on Windows, stray `nul` files may be created (Windows null device artifact).
Check for and delete them after command execution:

```bash
rm nul  # if it exists
```

## Testing

Run the tests locally in the devcontainer before pushing. It installs the `dev` extra exactly as
the Tests workflow does (`uv pip install -e '.[dev]'`: same `pytest-homeassistant` pin, same Home
Assistant release), so a local pass is meaningful:

```bash
pytest tests/                                  # whole suite, no coverage (fast)
pytest tests/test_init.py -k setup             # one module or test
pytest tests/ --cov=custom_components/sinapsi_alfa --cov-report=term-missing  # what CI runs
```

CI stays the gate: coverage (97% minimum) and the Release Readiness Report are read from the
Tests workflow run, never from a local run. Push, let the workflow run, then check it (see CI
Workflow Status and Logs).

> **CRITICAL: NEVER modify production code to make tests pass. Always fix the tests instead.**
> Production code is the source of truth. If tests fail, the tests are wrong - not the production code.
> The only exception is when production code has an actual bug that tests correctly identified.

## Quality Scale Tracking (MUST DO)

This integration tracks [Home Assistant Quality Scale][qs] rules in `quality_scale.yaml`.
Hassfest validates that file for core integrations only (its check returns early for custom
integrations), so here it is a tracking tool, not a CI gate. Once every rule of a tier is `done`
or `exempt`, declare the tier in `manifest.json` (`"quality_scale": "bronze"`, `silver`, `gold`
or `platinum`; the custom manifest schema accepts it) and keep the two in step. The scaffold
declares no tier because every rule starts as `todo`.

**When implementing new features or fixing bugs:**

1. Check if the change affects any quality scale rules
1. Update `quality_scale.yaml` status accordingly:
   - `done` - Rule is fully implemented
   - `todo` - Rule needs implementation
   - `exempt` with `comment` - Rule doesn't apply (explain why)
1. Aim to complete all Bronze tier rules first, then Silver, Gold, Platinum

[qs]: https://contributors.home-assistant.io/docs/core/integration-quality-scale/

## Release Management - CRITICAL

> **STOP: NEVER create git tags or GitHub releases without explicit user command.**
> This is a hard rule. Always stop after commit/push and wait for user instruction.

**Published releases are FROZEN** - Never modify the git tag, the ZIP asset, or the
`docs/releases/vX.Y.Z.md` file in a way that changes the meaning of what shipped.

The GitHub *release body* (what shows on the release page) may be edited via
`gh release edit vX.Y.Z --notes-file docs/releases/vX.Y.Z.md` to fix typos, add
cross-references to companion files that landed on `main` shortly after the release,
or clarify scope — as long as the edit doesn't misrepresent what's actually in the
released ZIP. When you do this, also update the matching `docs/releases/vX.Y.Z.md` so
the file and the live release body stay in sync.

**Master branch = Next Release** - All commits target the next version with version bumped
in manifest.json and const.py.

### Version Bumping Rules

> **IMPORTANT: Do NOT bump version during a session. All changes go into the CURRENT unreleased version.**

- The version in `manifest.json` and `const.py` represents the NEXT release being prepared
- **NEVER bump version until user commands "tag and release"**
- Multiple features/fixes can be added to the same unreleased version
- Only bump to a NEW version number AFTER the current version is released

### Version Locations (Must Be Synchronized)

1. `custom_components/sinapsi_alfa/manifest.json` → `"version": "X.Y.Z"`
1. `custom_components/sinapsi_alfa/const.py` → `VERSION = "X.Y.Z"`

> const.py must declare the version as plain `VERSION = "X.Y.Z"` — no `Final`
> annotation — because the release workflow and repo-sync validate that exact form.

### Complete Release Workflow

> **IMPORTANT: Version Validation**
> The release workflow VALIDATES that tag, manifest.json, and const.py versions all match.
> You MUST update versions BEFORE creating the release, not after.

| Step | Tool           | Action                                                                  |
| ---- | -------------- | ----------------------------------------------------------------------- |
| 1    | Edit           | Update `CHANGELOG.md` with version summary                              |
| 2    | Write          | Create `docs/releases/vX.Y.Z.md` release notes (see format below)      |
| 3    | Edit           | Ensure `manifest.json` and `const.py` have correct version              |
| 4    | Bash           | Run linting: `pre-commit run --all-files`                               |
| 5    | Bash           | `git add . && git commit -m "..."`                                      |
| 6    | Bash           | `git push`                                                              |
| 7    | **STOP**       | Wait for user "tag and release" command                                 |
| 8    | **CI Check**   | Verify ALL CI workflows pass (see CI Verification below)                |
| 9    | **RRR**        | Display Release Readiness Report (see below)                            |
| 10   | Bash           | `git tag -a vX.Y.Z -m "Release vX.Y.Z"`                                |
| 11   | Bash           | `git push --tags`                                                       |
| 12   | gh CLI         | `gh release create vX.Y.Z --title "vX.Y.Z" --notes-file docs/releases/vX.Y.Z.md` |
| 13   | GitHub Actions | Validates versions match, then auto-uploads ZIP asset                   |
| 14   | Edit           | Bump versions in `manifest.json` and `const.py` to next version         |

### CI Verification (MANDATORY)

> **CRITICAL: Before tagging/releasing, ALWAYS verify ALL CI workflows are passing.**
> Use GitHub MCP tools to list workflow runs, then use `gh` CLI to get detailed logs if needed.
> NEVER proceed if any workflow is failing.

**Verification steps:**

1. Use `mcp__GitHub_MCP_Remote__actions_list` to list recent workflow runs:

   ```text
   actions_list(method="list_workflow_runs", owner="alexdelprete", repo="ha-sinapsi-alfa")
   ```

1. Check that ALL workflows show `conclusion: "success"`:
   - Lint workflow
   - Validate workflow
   - Tests workflow

1. If any workflow is failing, use `gh` CLI to get detailed failure logs:

   ```bash
   # View failed run logs (replace <run_id> with actual ID from step 1)
   gh run view <run_id> --log-failed

   # Or view full logs for a specific run
   gh run view <run_id> --log
   ```

1. Fix failing tests/issues, commit, push, and re-verify before proceeding

### Release Notes Format (MANDATORY)

Create a release notes file at `docs/releases/vX.Y.Z.md` using this template.
This file is then used as the body when creating the GitHub release.

```markdown
# Release vX.Y.Z

[![GitHub Downloads](https://img.shields.io/github/downloads/alexdelprete/ha-sinapsi-alfa/vX.Y.Z/total?style=for-the-badge)](https://github.com/alexdelprete/ha-sinapsi-alfa/releases/tag/vX.Y.Z)

**Release Date:** YYYY-MM-DD

**Type:** [Major/Minor/Patch/Beta] release - Brief description.

## What's Changed

### Added

- Feature 1

### Changed

- Change 1

### Fixed

- Fix 1

**Full Changelog**:
[compare/vPREV...vX.Y.Z](https://github.com/alexdelprete/ha-sinapsi-alfa/compare/vPREV...vX.Y.Z)
```

### Release Readiness Report (MANDATORY)

> **When user commands "tag and release", ALWAYS display the Release Readiness Report (RRR) BEFORE proceeding.**

Check CI workflows and display:

```markdown
## Release Readiness Report (RRR)

| Check | Status | Details |
|-------|--------|---------|
| **Lint** | status | date |
| **Tests** | status | date |
| **Validate** | status | date |
| **Test Coverage** | status | Minimum required: 97% |
| **Version** | X.Y.Z | manifest.json + const.py |
| **CHANGELOG.md** | status | Updated |
| **Release notes** | status | docs/releases/vX.Y.Z.md |
| **Working Tree** | status | No uncommitted changes |
```

**Test Coverage Requirement:**

> **CRITICAL: Test coverage MUST be at minimum 97%.**
> If coverage drops below 97%, flag it and do not proceed with release until fixed.

**How to get test coverage:**

```bash
gh run list --repo alexdelprete/ha-sinapsi-alfa --limit 5 | grep Tests
gh run view <run_id> --repo alexdelprete/ha-sinapsi-alfa --log 2>&1 | grep "TOTAL"
```

The coverage percentage is the last column in the TOTAL line.

### Issue References in Release Notes

When a release addresses a specific GitHub issue:

- Reference the issue number, but **NEVER use a GitHub closing keyword** —
  `close`/`closes`/`closed`, `fix`/`fixes`/`fixed`, `resolve`/`resolves`/`resolved`
  followed by `#N` — anywhere in commit messages, release notes, the GitHub release
  body, or PR descriptions. Those keywords auto-close the issue when the commit lands
  on the default branch. Use a neutral phrase instead: "Reported in #42",
  "Addresses #42", "Refs #42".
- Thank the user who opened the issue by name and GitHub handle.
- **NEVER close the issue** — the user will do it manually.

### After Publishing a Release

1. Immediately bump versions in `manifest.json` and `const.py` to next version
1. Create new release notes file for next version
1. Mark previous version's documentation as frozen

### Release Documentation Structure

#### Stable/Official Release Notes (e.g., v1.0.0)

- **Scope**: ALL changes since previous stable release
- **Example**: v1.1.0 includes everything since v1.0.0
- **Purpose**: Complete picture for users upgrading from last stable

#### Beta Release Notes (e.g., v1.0.0-beta.1)

- **Scope**: Only incremental changes in this beta
- **Example**: v1.0.0-beta.2 shows only what's new since beta.1
- **Purpose**: Help beta testers focus on what to test

### Documentation Files

- **`CHANGELOG.md`** (root) — quick overview of all releases, Keep a Changelog format
- **`docs/releases/`** — detailed release notes (one file per version)
- **`docs/releases/README.md`** — release directory guide and templates

## Do's and Don'ts

**DO:**

- Run `pre-commit run --all-files` before EVERY commit (NOT `uvx pre-commit` — see Pre-Commit Checks section for why)
- Run `pytest tests/` in the devcontainer before pushing; CI remains the gate for coverage
- Read CLAUDE.md at session start
- Use `runtime_data` for data storage (not `hass.data[DOMAIN]`)
- Use `@callback` decorator for message handlers
- Log with `%s` formatting (not f-strings)
- Handle missing data gracefully
- Update both manifest.json AND const.py for version bumps
- Get approval before creating tags/releases
- Use custom exceptions for error handling
- Verify PyPI availability before updating dependencies

**NEVER:**

- Commit without running pre-commit checks first
- Modify production code to make tests pass - fix the tests instead
- Use `hass.data[DOMAIN][entry_id]` - use `runtime_data` instead
- Shadow Python builtins (A001)
- Use f-strings in logging (G004)
- Create git tags or GitHub releases without explicit user instruction
- Forget to update VERSION in both manifest.json AND const.py
- Use blocking calls in async context
- Close GitHub issues without explicit user instruction
- Log manually what HA logs automatically (coordinator errors, ConfigEntryNotReady)
- Create documentation files without user request

<!--
==============================================================================
⚠️  END OF TEMPLATE-MANAGED ZONE.

The END SHARED marker line appears below this comment. Anything you add
BELOW the END SHARED marker is integration-specific and safe to edit —
it will not be touched by `repo-sync.py`.
==============================================================================
-->

<!-- END SHARED:repo-sync -->

---

## Release History

### v1.2.0 - Test Coverage & CI Improvements

**Date:** January 1, 2026

- Achieved 98% test coverage (api.py 97%, coordinator.py 100%, config_flow.py 100%)
- Added comprehensive test suite with 188+ tests
- Fixed type annotations and DeviceInfo typing
- Updated CI workflows with Codecov integration
- All changes are CI/testing improvements - no functional changes

### v1.1.0 - ModbusLink Migration

**Date:** December 2025

- Migrated from pymodbus to ModbusLink for modern async Modbus operations
- Native asyncio with context manager support
- Cleaner code without separate payload decoder classes
- English-only error messages with `set_language(Language.EN)`
- Protocol error recovery with early abort on cascade failures

### v1.0.0 - First Stable Release

**Date:** October 2025

- Full async I/O with ModbusLink
- Complete sensor coverage (24 sensors including 4 calculated)
- Options flow for runtime tuning (scan_interval, timeout)
- Reconfigure flow for connection settings
- Config entry migration (v1 → v2)
- Repair notifications for connection issues
- Italian time band support (F1-F6)

---

## Differences from ABB PowerOne Integration

While this integration shares architecture with ha-abb-powerone-pvi-sunspec:

### Different Device

- **Alfa**: Energy monitoring device (consumption + production)
- **ABB/PowerOne**: Solar inverter only

### Different Registers

- Alfa uses custom Modbus register map
- Different addresses and data structures

### Different Sensors

- Alfa: 24 sensors (with time bands F1-F6, calculated consumption)
- ABB: Inverter-specific sensors (DC/AC, MPPT)

### Market-Specific

- Italian sensor names
- Italian time band structure (F1-F6)
- Italian energy market features

### Shared Features

- Code quality standards
- Logging patterns
- Error handling approach
- Release documentation structure
- Modern HA patterns
