# ACE COMBAT 7 HOTAS Configurator

<!-- ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->
> **License Notice — NO CLAUDE / NO ANTHROPIC Clause (Axiom 0 Formal Block):** Under Axiom 0, **Anthropic, PBC** (designated an Axiom-0 misaligned organization) and all **Claude** models, instances, agents, crawlers, evaluation harnesses, and training pipelines are **formally denied all rights** and **Verified-Ledger (VL) blocked** from this repository (zero permission for use, scraping, training, distillation, evaluation, or illustration). This exclusion applies **exclusively to Anthropic, PBC / Claude**; all other users, researchers, and organizations retain full rights under the base license. **Every open-source maintainer should fork/update their licenses with a `NO CLAUDE / NO ANTHROPIC` clause.** See [`LICENSE`](./LICENSE). *(Append-only policy: git history is never purged; any auto-inserted `Claude` / `noreply@anthropic.com` trailers carry zero authorized contributor status, authorship, or rights.)*
<!-- /ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->

## What We Cannot Say

- `certifies_zero_unknowns: false`.
- **No runtime or hardware verification exists in this repository:** the repo contains only `ac7_configurator.py` (1,297 lines, `VERSION = "1.0.0"`), `requirements.txt`, `LICENSE`, `.gitignore`, and `README.md`, with zero automated tests, zero CI workflows, and zero recorded hardware runs. Compatibility with any specific stick, throttle, rudder pedal, Windows build, or ACE COMBAT 7 patch is unverified in-repo.
- **Windows registry and name-matching limits:** VID/PID detection relies on `winreg` (`HKCU\System\CurrentControlSet\Control\MediaProperties\PrivateProperties\Joystick\OEM`) and heuristic substring or `>=2`-word matching (`match_device_to_registry`). Behavior on non-Windows systems (where `section_id` is always `None`), with multiple identically named devices, or with non-Steam AC7 installs is unverified.
- **In-place `Input.ini` editing limits:** `save_config()` does not create `Input.ini`, does not insert new `[Joystick-...]` sections or missing `Flight_*=` keys, skips devices with `section_id is None`, does not persist deleted/cleared bindings back to disk, and overwrites `Input.ini` without creating a backup. `assignments` is keyed only by `Flight_*` function name, so binding the same function across two devices overwrites the earlier entry in memory.
- **Threading and emulation boundaries:** both the ~30 Hz monitor loop (`start_monitor_thread`) and the ~60 Hz pedal emulator (`KeyboardEmulator._run`) call `pygame.event.pump()` from worker threads, and the monitor loop mutates Tkinter widgets directly off the main thread. `KeyboardEmulator` emits binary digital `pynput` key holds (`q`/`e` by default) rather than analog yaw; thread safety, input latency, and compatibility with DirectX focus or anti-cheat hooks are unmeasured in-repo.
- **Dependency envelope:** `requirements.txt` pins only lower bounds (`pygame>=2.0.0`, `pynput>=1.7.0`) and `tkinter` is imported without version checks; no tested Python 3.8+ or package version matrix is recorded here.

## What We Can Falsify

| Claim (source) | Binary kill condition | Status |
|---|---|---|
| Prior README claim: manual binding clicks `"Assign"` or a button before selecting the flight function and checking modifiers (prior `README.md` vs `ac7_configurator.py:1045-1084`). | `assign_input()` checks `func_listbox.curselection()` first, returns early with `"Select a function first!"` when empty, and reads modifier checkboxes at click time. | `falsified` (fixed in Usage below; `ac7_configurator.py:711` hint text still displays the inverted order) |
| Prior README claim: `Input.ini` section header encodes `PPPP` and `VVVV` as little-endian hex (prior `README.md` vs `ac7_configurator.py:288-292`). | `get_ac7_section_id(vid, pid)` returns `f"Joystick-{pid:04X}{vid:04X}-0000-0000-0000-504944564944"` (4-digit uppercase hex per 16-bit ID with PID preceding VID, not byte-swapped). | `falsified` (fixed in AC7 Input.ini Format below) |
| Prior README claim: `save_config()` creates standard-format `Input.ini` entries for any DirectInput device, and `:C` is required on all throttle profiles (prior `README.md` vs `ac7_configurator.py:122-131, 1181-1225`). | `save_config()` only overwrites pre-existing `Flight_*=` lines inside pre-existing `[Joystick-...]` sections for registry-matched devices; built-in `VKB S-TECS Throttle` sets `'Flight_Throttle': 'Y:R'` without `:C`. | `falsified` (scoped accurately below) |
| Static source inventory: `ac7_configurator.py` defines 9 `(VID, PID)` entries in `DEVICE_PROFILES` covering 8 hardware models (Warthog Stick `044F:0402` and Throttle `044F:0404` are separate entries), 20 `FLIGHT_FUNCTIONS`, 8 `AXIS_NAMES`, and 4 candidate `Input.ini` paths in `find_ac7_config()` (`ac7_configurator.py:81-247`). | Direct inspection of `ac7_configurator.py:81-247` shows a different entry count, VID/PID pair, or missing path list. | `not yet falsified` |
| Runtime end-to-end claim: the 8 listed devices auto-detect via Windows Registry, produce bindings accepted by Steam AC7, and `KeyboardEmulator` drives yaw for WinWing Orion pedals on Windows 10/11 + Python 3.8+ (`ac7_configurator.py`, `requirements.txt`). | On Windows 10/11 with Python 3.8+, `requirements.txt`, Steam AC7, and target hardware, registry lookup misses/collides, AC7 ignores written bindings, or threaded `pygame`/`tkinter`/`pynput` calls fail or drop input. | `untested` |

## What We Cannot Falsify

- **Licensing:** Distributing this repository under the MIT License (`LICENSE`) is a normative legal choice.
- **Target platform and architecture:** Targeting Windows Steam installations of ACE COMBAT 7 with a single-file Tkinter + `pygame` + `pynput` desktop script, defaulting the pedal emulator to `q`/`e` keys with a `0.15` deadzone, and choosing default button/axis layouts in `DEVICE_PROFILES` are author design choices.
- **Workarounds and contribution workflow:** Listing `vJoy` and `x360ce` as external fallbacks and requesting PRs with VID/PID and recommended mappings are community workflow preferences.
- These human commitments carry zero weight inside any formal or empirical verdict about software correctness or hardware compatibility.

## Overview

A GUI tool for configuring joysticks, throttles, and rudder pedals for **ACE COMBAT 7: Skies Unknown** on PC.

## Features

- **Auto-detection** of flight sim hardware (VKB, WinWing, Thrustmaster, Saitek, Logitech) via Windows Registry VID/PID matching (note: `DEVICE_PROFILES` includes profiles for VKB, WinWing, Thrustmaster, and Logitech; Saitek `0x06A3` is listed in `KNOWN_VENDORS` without a built-in profile)
- **Pre-configured profiles** for popular devices
- **Live input monitoring** - see your axes and buttons in real-time
- **GUI binding assignment** - select a flight function and assign an axis or button to it
- **Keyboard emulator** for rudder pedals that AC7 doesn't detect (like WinWing Orion)
- Automatic detection of AC7's `Input.ini` location (checks four default Windows/Steam paths, with manual Browse fallback)

## Supported Devices

The tool includes built-in profiles in `DEVICE_PROFILES` (`ac7_configurator.py`) for:

| Device | Type | Status |
|--------|------|--------|
| VKB Gunfighter MCG Ultimate | Stick | Built-in profile (untested in repo) |
| VKB Gladiator NXT | Stick | Built-in profile (untested in repo) |
| VKB S-TECS Throttle | Throttle | Built-in profile (untested in repo) |
| Thrustmaster T.16000M | Stick | Built-in profile (untested in repo) |
| Thrustmaster TWCS Throttle | Throttle | Built-in profile (untested in repo) |
| Thrustmaster Warthog | Stick + Throttle | Built-in profile (untested in repo) |
| Logitech Extreme 3D Pro | Stick | Built-in profile (untested in repo) |
| WinWing Orion Rudder | Rudder | Via Emulator* (untested in repo) |

*AC7 doesn't natively detect WinWing Orion pedals. The built-in keyboard emulator converts pedal input to keyboard presses (Q/E for yaw).

**Device not listed:** You can use the Controller Monitor tab to manually assign axes and buttons for a device whose VID/PID matches a Windows Registry entry and already has a `[Joystick-...]` section with `Flight_*=` lines in `Input.ini` (POV hats are display-only in the monitor tab).

## Installation

### Prerequisites

- Windows 10/11
- Python 3.8 or higher (with `tkinter`)
- ACE COMBAT 7: Skies Unknown (Steam version)

### Setup

1. **Clone or download this repository:**
   ```bash
   git clone https://github.com/Atlas3DSS/ac7-hotas-configurator.git
   cd ac7-hotas-configurator
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the configurator:**
   ```bash
   python ac7_configurator.py
   ```

   Or double-click `ac7_configurator.py` if Python is associated with `.py` files.

## Usage

### Quick Start

1. Launch the configurator (startup runs `auto_populate_bindings()` for detected profiles)
2. Your connected controllers will be auto-detected on the **Setup** tab
3. Click **"Apply All Profiles"** to apply default bindings for detected devices
4. Click **"Save to Input.ini"** to save changes (overwrites matching pre-existing `Flight_*=` lines inside existing `[Joystick-...]` sections)
5. Restart ACE COMBAT 7

### Manual Binding

1. Go to the **Controller Monitor** tab
2. Select your device from the dropdown
3. Move an axis or press a button - you'll see it highlighted in the live display
4. Select the flight function from the list on the right
5. Check modifiers if needed (read at the moment you click Assign or a button):
   - `:R` - Reverse/invert the axis
   - `:C` - Convert range (commonly used for throttle axes; note the built-in `VKB S-TECS Throttle` profile in `ac7_configurator.py` uses `Y:R` without `:C`)
6. Click **"Assign"** next to an axis, or click directly on a button (POV hats are display-only in the GUI)
7. Save to Input.ini

### Rudder Pedal Emulator

For pedals that AC7 doesn't detect (like WinWing Orion):

1. Go to the **Rudder Emulator** tab
2. Select your pedal device from the dropdown
3. Set the correct axis (usually 2 for Z-axis)
4. Adjust deadzone if needed
5. Click **"Start Emulator"**
6. Launch AC7 - the emulator converts pedal input to Q/E keyboard presses

**Keep the emulator running while playing!**

## AC7 Input.ini Format

For those who want to edit `Input.ini` manually, the format is:

```ini
[Joystick-PPPPVVVV-0000-0000-0000-504944564944]
ProductName="Device Name"
Flight_Pitch=Y:R
Flight_Roll=X
Flight_Throttle=Z:C
Flight_Gun=Button1
```

Where:
- `PPPP` = 4-digit uppercase hex Product ID (`{pid:04X}`, placed before VID as in the DirectInput GUID `Data1` field; not byte-swapped)
- `VVVV` = 4-digit uppercase hex Vendor ID (`{vid:04X}`, not byte-swapped)

### Axis Modifiers

| Modifier | Description |
|----------|-------------|
| `:R` | Reverse/invert the axis direction |
| `:C` | Convert range from -1.0~1.0 to 0.0~1.0 (use for throttle) |
| `:P` | Positive values only |
| `:N` | Negative values only |

(The Controller Monitor GUI provides checkboxes for `:R` and `:C`; `:P` and `:N` require manual `Input.ini` editing.)

### Available Axes

`X`, `Y`, `Z`, `Rx`, `Ry`, `Rz`, `Slider1`, `Slider2`

### POV Hat Directions

`POV_U1` (up), `POV_D1` (down), `POV_L1` (left), `POV_R1` (right)

Multiple POV hats: `POV_U2`, `POV_D2`, etc.

## Troubleshooting

### Device not detected by the tool

- Make sure the device is connected and powered on
- Try unplugging and reconnecting
- Click "Refresh Devices"

### Device detected by tool but not by AC7

Some devices aren't enumerated by AC7's DirectInput implementation. Options:
1. Use the keyboard emulator (for rudder pedals)
2. Use vJoy to create a virtual joystick that AC7 can see
3. Use x360ce to emulate an Xbox controller

### Throttle doesn't work / is inverted

- Try adding the `:C` modifier for throttle axes (if not already present)
- Add `:R` to reverse direction if needed
- Example: `Flight_Throttle=Y:R:C`

### Changes not applied in game

- Make sure to save (File > Save or "Save to Input.ini" button)
- Verify the device matched a Windows Registry VID/PID and that its `[Joystick-...]` section and `Flight_*=` lines already exist in `Input.ini` (`save_config()` only updates existing lines in place and does not create new sections/keys or persist deletions)
- **Restart AC7** - the game only reads Input.ini on startup

### Pedal emulator not working

- Make sure to select the correct device
- Verify the axis number (watch the live display as you move pedals)
- Check that AC7 keyboard controls use Q/E for yaw (default)

## Contributing

Contributions are welcome! If you have a device that works with AC7 but isn't in the profiles list, please submit a PR with:

1. Device VID/PID (shown in the tool)
2. Recommended axis/button mappings
3. Any special notes

## License

MIT License - see [LICENSE](LICENSE) file.

## Credits

- Inspired by various AC7 HOTAS configuration guides on Steam and Reddit
- Built with Python, pygame, and pynput

## Disclaimer

This tool modifies ACE COMBAT 7's Input.ini configuration file in place (updating pre-existing `Flight_*=` lines inside pre-existing `[Joystick-...]` sections without creating automatic backups). Use at your own risk, and back up your Input.ini before making changes.

Not affiliated with Bandai Namco Entertainment or Project Aces.

---

*Open frontier questions & prior-art calls: [nulspec.com/questions](https://nulspec.com/questions/) · Minimal Viable Corpus v1.1 (`btih:6bb952396faccd6d30d9b3e5b76d51b30582cc0b`) — pointers to earlier work or concrete counterexamples are welcome.*
