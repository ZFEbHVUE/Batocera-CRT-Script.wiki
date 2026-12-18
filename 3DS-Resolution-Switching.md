# 🎮 3DS Resolution Switching

**Batocera v44** uses **Azahar** by default for Nintendo 3DS. With the Batocera CRT Script on X11, you can use **HOTKEY + X** to switch between **400×240** and **320×240** while playing.

This setup keeps the right stick and R3 working as a stylus. It applies only to **standalone Azahar**. The Libretro core keeps its own controls.

<details>
<summary><strong>📚 Table of Contents (click to expand)</strong></summary>

- [Controls](#controls)
- [Check your video modes](#check-your-video-modes)
- [Create the resolution script](#create-the-resolution-script)
- [Add the evmapy shortcut](#add-the-evmapy-shortcut)
- [Test in a game](#test-in-a-game)
- [Troubleshooting](#troubleshooting)
- [Undo the change](#undo-the-change)

</details>

---

## Controls

| Player 1 input | Action |
|---|---|
| Right stick (`joystick2`) | Move the stylus pointer |
| Press the right stick (`R3`) | Tap the touchscreen with a left mouse click (`BTN_LEFT`) |
| **HOTKEY + L2** | Swap the 3DS screens |
| **HOTKEY + R2** | Cycle through Azahar's screen layouts |
| **HOTKEY + X** | Switch the CRT output between 400×240 and 320×240 (added by this guide) |

The top screen is **400×240** in 2D. The bottom touchscreen is **320×240**. **HOTKEY + X** changes the CRT output only. Azahar's screen layout and internal rendering resolution stay the same.

> The default Batocera shortcut for **Restore State** is **HOTKEY + X**. Standalone Azahar has no default restore action in v44. If you mapped that combination yourself, choose another unused shortcut for this guide.

---

## Check your video modes

First, make sure a 3DS game launches in standalone Azahar. From an SSH session, check the modes available for your CRT.

```bash
export DISPLAY=:0.0
export XAUTHORITY=/var/lib/.Xauthority
batocera-resolution listModes | grep -E '^(400|320)x240[.]60[.]00[0-9]{3}:'
```

For example, these entries come from the AMD `arcade_15` profile.

```text
320x240.60.00013:320x240 1.0:0:0 15KHz 60Hz
400x240.60.00030:400x240 1.0:0:0 15KHz 60Hz
```

Look for **one 60 Hz entry per size**. The last three digits can vary. If either mode is missing, check your CRT profile and graphics output before continuing. Avoid copying IDs from another setup.

In EmulationStation, open **Advanced System Options** for Nintendo 3DS or **Advanced Game Options** for one game. Choose one of these starting points.

| Video Mode | Screen Layout |
|---|---|
| **400×240** | **Top Only** |
| **320×240** | **Bottom Only** |

---

## Create the resolution script

Save the following as `/userdata/system/azahar-resolution` with Unix (LF) line endings and no file extension.

```bash
#!/bin/bash

# The final three digits of each mode ID depend on the installed CRT profile.
mode_id() {
    awk -F: -v size="$1" '
        NF > 1 && $1 ~ ("^" size "[.]60[.]00[0-9][0-9][0-9]$") {
            id = $1
            count++
        }
        END { if (count == 1) print id }
    ' /userdata/system/videomodes.conf
}

top=$(mode_id 400x240) || exit 1
bottom=$(mode_id 320x240) || exit 1
if [[ -z "$top" || -z "$bottom" ]]; then
    echo "Expected one 60 Hz mode each for 400x240 and 320x240." >&2
    exit 1
fi

current=$(batocera-resolution currentResolution) || exit 1
case "$current" in
    400x240) batocera-resolution setMode "$bottom" ;;
    320x240) batocera-resolution setMode "$top" ;;
    *) echo "Start in 400x240 or 320x240. Current output is $current." >&2
       exit 1 ;;
esac
```

Make it executable over SSH.

```bash
chmod +x /userdata/system/azahar-resolution
```

The script looks up both IDs in `/userdata/system/videomodes.conf` on each press. It leaves other resolutions alone and skips the switch if either size has zero or multiple matches.

> 💡 **Bloodred217** contributed the original resolution toggle idea and script logic.

---

## Add the evmapy shortcut

At launch, Batocera merges your shortcut with the [built-in Azahar controls](https://github.com/batocera-linux/batocera.linux/blob/8eab363dc6f0ce4304443fc0a61847b6ca002534/package/batocera/emulators/azahar/3ds.azahar.keys#L1-L15). The [v44 launcher](https://github.com/batocera-linux/batocera.linux/blob/batocera-44/python-src/batocera-launch/batocera_launch/devices/evmapy.py#L287-L354) ignores the combined filename `3ds.azahar.keys` in the user folder.

| File | Purpose |
|---|---|
| `/usr/share/evmapy/3ds.azahar.keys` | Batocera's built-in right-stick and R3 mappings. Leave this file unchanged. |
| `/userdata/system/configs/evmapy/azahar.keys` | Your shortcut for standalone Azahar. Create or edit this file. |
| `/userdata/system/configs/evmapy/3ds.keys` | System-wide mappings for 3DS emulators. Check this file if you followed the old Citra guide. |

> **Upgrading from Citra?** Back up your existing files. If `3ds.keys` contains only the old toggle, rename it to `3ds.keys.bak`. If it contains other mappings, remove only the action targeting `/userdata/system/citra-resolution` and keep the rest. An existing **HOTKEY + X** in `3ds.keys` takes priority over the same shortcut in `azahar.keys`.

Create the folder if needed.

```bash
mkdir -p /userdata/system/configs/evmapy
```

Save this JSON as **`/userdata/system/configs/evmapy/azahar.keys`**. If the file exists, back it up and add only the new action inside `actions_player1`. Use a comma between actions. Keep all other mappings.

```json
{
    "actions_player1": [
        {
            "trigger": ["hotkey", "x"],
            "type": "exec",
            "target": "/userdata/system/azahar-resolution",
            "description": "Toggle CRT output between 400x240 and 320x240"
        }
    ]
}
```

Batocera keeps the first action for each player and trigger. The new action leaves `joystick2` and `r3` free to use their built-in mappings.

---

## Test in a game

1. Relaunch a game from EmulationStation with **Top Only** and **400×240**.
2. Press **HOTKEY + L2** to show the touchscreen. Hold **HOTKEY**, tap **X** once and release both buttons. The CRT should now be at **320×240**.
3. Move the pointer with the right stick and press **R3** to tap a touchscreen control.
4. Repeat **HOTKEY + L2** and **HOTKEY + X** to return to the top screen at **400×240**. Check that **HOTKEY + R2** still cycles layouts.

Run this in the same SSH session before and after each **HOTKEY + X** press.

```bash
batocera-resolution currentResolution
```

You should see `400x240` → `320x240` → `400x240`.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Nothing changes | Check **Video Mode**. Starting at `321x240`, `2560x240` or any other size outside the pair will skip the switch. |
| The old script runs | Check the game's `.keys` file beside the ROM and then `3ds.keys`. Both take priority over `azahar.keys` for the same trigger. |
| The wrong screen is showing | Use **HOTKEY + L2** to swap screens. |
| The stylus or click stops working | Check the right stick and R3 in EmulationStation. Look for custom `joystick2` or `r3` actions that override the defaults. |
| The script works manually but the shortcut fails | Check that Player 1 has separate HOTKEY and X inputs. Verify the filename, permissions and JSON, then relaunch. |

<details>
<summary><strong>Check the active mappings over SSH</strong></summary>

With the game running, validate the JSON and inspect the merged file.

```bash
python3 -m json.tool /userdata/system/configs/evmapy/azahar.keys
cat /var/run/evmapy_merged.keys
```

Look for `joystick2`, `r3` and the target `/userdata/system/azahar-resolution`. Batocera regenerates the merged file at launch. Edit your user file instead.

To test the script independently, run the following in the same session. This switches the CRT mode once if the current mode and both entries match.

```bash
/userdata/system/azahar-resolution
```

</details>

## Undo the change

Remove just the new action from `azahar.keys`, or rename the file to `azahar.keys.bak` if it contains only this shortcut. Relaunch the game. Once no mapping uses it, you can remove `/userdata/system/azahar-resolution`.

---

**References** · [3DS default emulator](https://github.com/batocera-linux/batocera.linux/blob/batocera-44/python-src/batocera-launch/resources/defaults/config.yml#L21-L23) · [Default hotkeys](https://github.com/batocera-linux/batocera.linux/blob/batocera-44/python-src/batocera-launch/resources/hotkeys.keys#L21-L79) · [Screen layouts](https://github.com/batocera-linux/batocera.linux/blob/batocera-44/package/batocera/emulators/azahar/azahar.emulator.yml#L16-L46) · [Azahar hotkeys](https://github.com/batocera-linux/batocera.linux/blob/batocera-44/python-src/batocera-launch/batocera_launch/emulators/azahar.py#L148-L159) · [CRT video modes](https://github.com/ZFEbHVUE/Batocera-CRT-Script/blob/9ed31fda4ba7188d8cb863809e56aabad5b4af65/userdata/system/Batocera-CRT-Script/System_configs/VideoModes/Amd_NvidiaND_IntelDP/videomodes.conf_arcade_15#L13-L30)
