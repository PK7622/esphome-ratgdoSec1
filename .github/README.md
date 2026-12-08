# esphome-ratgdoSec1

A personal fork of [ratgdo/esphome-ratgdo](https://github.com/ratgdo/esphome-ratgdo) for a **Security+ 1.0** Chamberlain/LiftMaster opener with an **889LM** digital wall panel, running on a **ratgdo v2.5i** board.

It's the official firmware plus one change, kept in sync with upstream so the door still gets updates.

> The original upstream README is still in the repo root: [README.md](../README.md).

## Why this fork exists

On Security+ 1.0 openers, the ratgdo can act as the wall panel itself ("wall panel emulation") when it doesn't detect one. If the ratgdo boots before the 889LM has finished starting up — for example after a power cut — it can wrongly decide there is no panel and begin emulating. The ratgdo and the 889LM then both drive the same wire, and the door can open or close on its own.

[andy-cooper/esphome-ratgdo](https://github.com/andy-cooper/esphome-ratgdo) fixed this in June 2024 by disabling emulation at startup. This door ran that fork for years without problems, but it stopped receiving upstream updates (219 commits behind as of December 2026). This fork applies the same fix on top of current upstream code.

Upstream has since added its own wall-panel startup detection (PRs #305/#306) and further Security+ 1.0 fixes (#548, #704), so this fork may eventually be unnecessary. Until that is proven on this door, the fix stays.

## What's changed from upstream

| File | Change |
|------|--------|
| `components/ratgdo/secplus1.cpp` | `this->wall_panel_emulation();` inside `Secplus1::sync()` is commented out, so the ratgdo never starts emulating the wall panel. |
| `base_secplusv1.yaml` | `external_components` URL points at this fork, so the patched C++ is what gets compiled. |
| `static/v25iboard_secplusv1.yaml` | Package and `dashboard_import` URLs point at this fork. |
| `.github/README.md` | This file. |

Everything else is identical to upstream.

> ⚠️ **Only use this with a digital wall panel (889LM or similar).** With a plain push-button wall control, the ratgdo relies on emulation to read door status. With emulation disabled, it will never know whether the door is open or closed.
>
> Only the **v2.5i Security+ 1.0** config is repointed. Other `*_secplusv1.yaml` board configs in this repo still load the unpatched upstream code.

## Using it

In the device's ESPHome config:

```yaml
packages:
  ratgdo.esphome: github://PK7622/esphome-ratgdoSec1/v25iboard_secplusv1.yaml@main
```

Then in ESPHome:

1. Make sure ESPHome is **2026.4.0 or newer** (upstream's minimum).
2. **Clean Build Files**, then **Install**.
3. Check the start of the compile log: every source should be `PK7622/esphome-ratgdoSec1`. Any `ratgdo/esphome-ratgdo` line means a URL was missed.
4. Open and close the door once without stopping to calibrate.

### Expected log output

- ✅ `Wall panel detected`
- ❌ `No wall panel detected. Switching to emulation mode.` — should never appear.

## Testing after a change

Run these after the first flash and after every sync:

1. **Opener power cut:** switch off the opener only for ~30 s, restore, watch the door and logs for 2 minutes.
2. **Full power cut:** switch off both the opener and the ratgdo, restore, watch again.
3. After each, send **Close** while the door is already closed. The door must not move.

Recommended Home Assistant safeguard: since Security+ 1.0 commands are toggles, only let automations send Close when the door is reported as `open`.

## Getting upstream updates

1. On this repo's GitHub page, click **Sync fork → Update branch**.
2. In ESPHome, **Clean Build Files**, then **Install**.
3. Run the tests above.

If GitHub reports a **conflict**, upstream changed one of the files listed above. Choose **Discard commits**, then re-apply the three changes in the table (the `secplus1.cpp` line and the two URLs) and recreate this README if needed.

## Rolling back

To return to Andy Cooper's original fork, set the device's package line back to:

```yaml
  ratgdo.esphome: github://andy-cooper/esphome-ratgdo/v25iboard_secplusv1.yaml@main
```

To go fully upstream (no fix):

```yaml
  ratgdo.esphome: github://ratgdo/esphome-ratgdo/v25iboard_secplusv1.yaml@main
```

## Credits

- [ratgdo/esphome-ratgdo](https://github.com/ratgdo/esphome-ratgdo) — the ESPHome firmware this is built on.
- [andy-cooper](https://github.com/andy-cooper/esphome-ratgdo) — the original emulation fix for 889LM wall panels.

Licensed under the same terms as upstream — see [LICENSE](../LICENSE).
