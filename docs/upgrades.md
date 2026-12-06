# Home Assistant upgrades

What each Home Assistant release was checked for before the house moved to it, how, and
what is still unverified. Newest first.

## 2026.12 — triaged 2026-12-05, before upgrading from 2026.11.3

**Safe for `sonance_dsp` 0.5.2, with no change to the integration's code.** What changed
with this triage is the tests, because CI had stopped running current Home Assistant
([below](#the-test-harness-had-stopped-following-home-assistant)), and with them the
minimum: Home Assistant 2026.11, up from 2026.9 ([why](#the-minimum-is-now-202611)). This
covers this integration only, not the rest of the house ([unverified](#still-unverified)).

### The flow result claim: true

The claim ([#25](https://github.com/worthingtony/ha-sonance-dsp/issues/25)): 2026.12.0
makes a flow step that returns a plain-string `type` raise `TypeError`, where it used to log
a deprecation warning.

- **Release notes**, *Backward-incompatible changes*, *Custom integrations: data entry
  flows*: say exactly that. Deprecated since 2022.7, and due to break in 2025.1. Read from
  the post's source, `source/_posts/2026-12-02-release-202612.markdown` in
  home-assistant.io.
- **Core PR [#189583](https://github.com/home-assistant/core/pull/189583)**, merged
  2026-11-02: in `FlowManager._async_handle_step`, the fallback that converted a string to
  `FlowResultType` and logged becomes a `TypeError` ("… returned result type 'form', which
  is not a FlowResultType"), raised after removing the flow from progress. It applies to
  every data entry flow: config, options, subentry and repair flows alike.
- **In the release:** the merge commit is in tag `2026.12.0` and not in `2026.11.3`
  (GitHub compare). The installed 2026.12.0 raises it (`data_entry_flow.py:557`); 2026.11.3
  still has the fallback, marked `breaks_in_ha_version="2025.1"`.

One thing the claim leaves out: the check applies to what a step *returns*. An `AbortFlow`
raised by `_abort_if_unique_id_configured` is made into a result by the flow manager, so it
is always the enum.

### This integration's flows: safe

Found with Home Assistant installed, not by grep: every `FlowHandler` subclass in the
package, and the `async_step_*` methods each one defines.

| Flow | Step | Every result comes from |
|---|---|---|
| `SonanceConfigFlow` | `async_step_user` | `async_create_entry` (`config_flow.py:146`), `async_show_form(step_id="user")` (`:150`), and `_abort_if_unique_id_configured` (`:137`) for the duplicate |
| `SonanceOptionsFlow` (`OptionsFlowWithReload`) | `async_step_init` | `async_create_entry` (`:176`), `async_show_form(step_id="init")` (`:190`) |

There is no reauth, reconfigure, subentry or repair flow: the repair issues are not fixable
(`checks.py:156`). `SonanceCoordinator.async_step_volume` steps a zone's volume; it is not a
flow step. The package's other `return {` build the saved zone state
(`coordinator.py:932`) and the zone power map (`http_api.py:274`), not flow results. Both
forms already pass `step_id`, which 2027.5 makes required.

**The tests cover it on 2026.12, and only from 2026.12.** Every outcome of both flows (the
form, each error, the entry, the duplicate abort, the options form and its save) goes
through the flow manager in `test_config_flow.py`, and `config_flow.py` is 100 % covered,
which CI gates on. No test calls a step directly. On 2026.12 the flow manager itself
rejects a string type, so any of those tests would fail.

Checked with a negative control, then reverted: the user step's form and the options
flow's entry rewritten to return the strings `"form"` and `"create_entry"`.

| Home Assistant | `test_config_flow.py` |
|---|---|
| 2026.12.0 | 14 failed, 5 passed. All 14 on the `TypeError`: 10 at the user step's form, 4 at the options entry |
| 2026.11.3 | 19 passed; only the deprecation warning in the log |

On anything older than 2026.12, then, a string type passes every test. That is why the
harness had to move.

### Other 2026.12 risks

| Risk | Where it would be | Finding |
|---|---|---|
| Dict-style access to `DeviceInfo`: deprecated in 2026.12, breaks in 2027.12 | `entity.py:60` | Built with keyword arguments. Never indexed, unpacked, tested with `in` or compared with a dict, in the integration or the tests. No `which is deprecated as device infos are dataclasses` warning in the 2026.12 run |
| The 11 device info constants in `homeassistant.const`: deprecated in 2026.12, removed in 2027.12 | — | None used: each name grepped across `custom_components/` and `tests/` |
| `friendly_name` changes | — | Nothing here reads `friendly_name`. The 2026.12 changes are for Matter, ZHA and HomeKit Device entities moved onto child devices. This integration makes no child devices, and a zone's name (its own name from the amp, under the device's) is built as before. Mirroring follows the linked player by entity ID, which those changes keep |
| `UNDEFINED` and `UndefinedType` deprecated | — | Not used |
| `step_id` required from 2027.5 | `config_flow.py` | Already passed in both forms |
| Visible, not breaking: the more-info dialog now shows stop for a player that can pause and stop | the zones | A zone offers stop while it is on and its linked player offers it, and stop goes to that player, as before |
| Optional: `UpdateFailedUnreachable`, new in 2026.12, logs an unreachable device at info instead of error | `coordinator.py` | Not adopted: it does not exist before 2026.12, and the minimum is 2026.11 |

**The release's backward-incompatible list** was read entry by entry. Apart from the flow
change, each entry is about one integration, AccuWeather through Zigbee Home Automation,
or the Supervisor's `supervisor/api` command and ingress headers; none is something this
code imports or calls.

**Developer posts.** Read in full: the two on device info, `UpdateFailedUnreachable`, the
`Undefined` sentinel, and the two on the Marketplace; from October, the ones on `step_id`
and on config entry functions returning `None` (custom integrations may still return a
boolean). The rest the release links (apps, cover tilt, dashboard cards, the vacuum repair,
frontend components, README sections, dashboard demos, Bluetooth, button events,
multicast) were judged by title as not touching this code.

### The test harness had stopped following Home Assistant

`pytest-homeassistant-custom-component` stopped at 0.13.375, which pins Home Assistant
**2026.10.4**. Its README now calls it broken and points to Home Assistant's own
`pytest-homeassistant`. CI kept installing the newest release of the old package it could
find, and kept passing:

- **py3.14** ran 2026.10.4, the only Home Assistant the old package's newest release can
  install since 2026-10-25, while the house moved to 2026.11.3.
- **py3.13** ran **2026.2.3**, older than the minimum stated then, 2026.9: every Home
  Assistant from 2026.3.0 needs Python 3.14.2 (PyPI), so pip found nothing newer.

The last run, 2026-11-30, passed 475 tests on each. CI had never run this code on the
release the house runs, or on the one it is moving to.

Now:

- The dev dependency is `pytest-homeassistant>=2026.11`. Each release pins the Home
  Assistant release of the same number. The floor matters: 0.1.x on PyPI is an unrelated
  2020 plugin with the same name, and an unpinned install on Python 3.13 would get it.
- CI runs on Python 3.14 only, takes the newest release, and prints the Home Assistant
  version it ran.
- The minimum Home Assistant is 2026.11.0, the oldest release the new package has
  ([below](#the-minimum-is-now-202611)).
- `requires-python` is `>=3.14.2`, what Home Assistant 2026.11.0 requires, and ruff
  targets Python 3.14 to match.
- The conftest fixture that enabled custom integrations is gone: the new `hass` fixture
  does it.
- `tests/testing_config/` is ignored. The new package keeps its shared config directory
  there, and `test_media.py` and `test_transport.py` write Home Assistant's default
  blueprints into it.

Runs on Python 3.14.10, in the repo's `.venv`:

| Home Assistant | Test package | Result |
|---|---|---|
| 2026.11.0, the new minimum (run 2026-12-06) | `pytest-homeassistant` 2026.11.0 | 475 passed |
| 2026.11.3, the house | `pytest-homeassistant` 2026.11.3 | 475 passed |
| 2026.12.0 | `pytest-homeassistant` 2026.12.0 | 475 passed; `config_flow.py` 100 %, total 96.1 %; `ruff check` clean |

With logs captured at WARNING, the 2026.11.3 and 2026.12.0 runs have no record from
`homeassistant.helpers.frame`, where Home Assistant reports a deprecated use. Outside the
integration's own loggers there are only the loader's custom-integration notice and
`aiohttp_fast_zlib`. The extra pytest warnings on 2026.12.0 are aiohttp's
`NotAppKeyWarning`, from Home Assistant's own `http` component.

### The minimum is now 2026.11

*Tony, 2026-12-06: "Raise to 2026.11".* `hacs.json` and the README said 2026.9. The new
test package starts at 2026.11, so CI can no longer install 2026.9 or 2026.10. Its last
run on anything older was the old package's, on 2026.10.4, on 2026-11-30. A minimum CI
cannot run is a promise nothing checks, and the house is on 2026.11.3 anyway.

Now `hacs.json` (`"homeassistant": "2026.11.0"`) and the README say 2026.11, the oldest
release the test package has. The suite passes on it locally (above), but CI runs only the
newest release, so nothing re-checks the minimum on each change
([unverified](#still-unverified)). HACS checks only that `homeassistant` is a string, and
hassfest does not read `hacs.json`; both pass in CI with the new value.

**It reaches HACS only with a release.** HACS reads `hacs.json` at the latest release tag,
not the default branch: in its source (`repositories/base.py` on hacs/integration's
default branch; HACS 2.0.5 is its latest release), `async_get_hacs_json` fetches the file
at `version_to_download()`, the newest tag, and the download check reads the chosen tag's
copy. Until a newer tag exists, HACS offers 0.5.2 with its 2026.9 minimum, which is still
true of 0.5.2: its code is unchanged here, and it passed its tests on 2026.10.4 on
2026-11-30.

So the version is now 0.5.3, as #24 went to 0.5.2 so that HACS had a release carrying its
new links. The repo writes down no release procedure; this follows that precedent, and
nothing is tagged. 0.5.3's code is 0.5.2's, with only `manifest.json`'s version changed:
once tagged, HACS on the Pi offers it as an update with nothing new in it but the minimum.

### What runs on the Pi

One read-only SSH probe, 2026-12-05: Home Assistant **2026.11.3** and `sonance_dsp`
**0.5.2** (its manifest's `version`), the version triaged here. Since the restart on
2026-12-01 at 20:33, the log has 55 lines naming `sonance_dsp`, none of them a deprecation
warning, and no line mentioning `FlowResultType`. That is weak evidence: the options
dialog may not have been opened since.

### Still unverified

- **The minimum, from now on.** CI takes the newest Home Assistant, so 2026.11.0 was checked
  by local runs on 2026-12-06, the last on this change's final code, not by CI. A CI job
  pinned to `pytest-homeassistant==2026.11.0` would keep checking it; there is none.
- **Which `hacs.json` HACS reads.** The release tag, from HACS's source; the HACS the Pi
  runs was not checked.
- **The files on the Pi**, matched by version number only, not compared with the repo.
- **2026.12 with the amplifier.** Tests mock it, so nothing has run on 2026.12 against the
  real amp. That comes with the upgrade: open the options dialog and save it, switch a zone
  on and change its volume, and look for new repair issues or log warnings.
- **The rest of the house.** Its other integrations, and its own exposure to the release's
  list (the Z-Wave JS server minimum; the Matter, ZHA and HomeKit Device naming changes),
  were not triaged here.
