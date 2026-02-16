## 🔧 How to Disable Mode Switching for AMD APUs (Per-Game with `switchres.ini`)

This guide explains how to **override SwitchRes resolution switching** on a per-game basis. It’s particularly useful when running on **AMD APUs** where unnecessary mode switching may cause screen flicker or other issues.

We will reference the main configuration documentation here:  
➡️ [switchres.ini override wiki page](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/switchres.ini-override)

---

## 🧩 Concept
																								

The idea is to create a **SwitchRes override INI** that prevents SwitchRes from changing video modes.
																
															  
															  
															  
															  

To avoid applying it globally, we’ll use **RetroArch Content Directory Overrides** (per-folder overrides).  
That means:

- You place games in a dedicated ROM subfolder (example: `240_no_mode_switch/`)
- RetroArch creates an override `.cfg` for that folder
- You then place the matching `*.switchres.ini` **in RetroArch’s config override folder** (NOT in the ROM folder)

Example folder tags:
- `224_no_mode_switch` for games running in 224p  
- `240_no_mode_switch` for games running in 240p
- `448_no_mode_switch` for games running in 448i
- `478_no_mode_switch` for games running in 478i
- `480_no_mode_switch` for games running in 480i

---

## 📁 Folder Structure Example (ROMs)

Organize your ROMs like this (PlayStation used as an example):

```text
/userdata/roms/psx/240_no_mode_switch/YourGame.bin
/userdata/roms/psx/224_no_mode_switch/AnotherGame.bin
```

---

## ⚙️ Create the Content Directory Override (RetroArch)

1. Launch a game from the subfolder (example: `/psx/240_no_mode_switch/`).
2. Open the **RetroArch Quick Menu**.
3. Go to:
   - **Overrides** → **Save Content Directory Overrides**
4. Exit the game.

This creates a `.cfg` file in the RetroArch core config folder:

```text
/userdata/system/configs/retroarch/config/<core_name>/
```

Example (path only — core name will vary):
```text
/userdata/system/configs/retroarch/config/<core_name>/240_no_mode_switch.cfg
```

✅ Tip: You only need this step to ensure RetroArch generates the correct folder name and location.
Once your *.switchres.ini override is in place (next section), you can delete the .cfg file if you don’t want RetroArch overrides affecting anything else in that folder.

---

## 🧷 Where the `.switchres.ini` Override MUST Go

Place a matching `.switchres.ini` in the **same RetroArch core config folder**:

```text
/userdata/system/configs/retroarch/config/<core_name>/240_no_mode_switch.switchres.ini
```

✅ Important: **Do NOT place `*.switchres.ini` inside `/userdata/roms/...`**  
SwitchRes overrides are loaded from RetroArch config paths, as documented on the override wiki page.

---

## 🔍 How to Find the Correct Resolution

1. Launch the game in Batocera.
2. Exit the game.
3. Check the following logs for the resolution that was used:
   ```text
   /userdata/system/logs/es_launch_stdout.log
   /userdata/system/logs/es_launch_stderr.log
   ```
4. Look for messages from SwitchRes like:
   ```text
   Switchres: modeline generated for 320x240@60.000
   ```

Use the detected resolution (e.g., 320x240) when deciding what fixed mode to force in your override file.

---

## ✏️ Sample `240_no_mode_switch.switchres.ini`

Create this file:

```text
/userdata/system/configs/retroarch/config/<core_name>/240_no_mode_switch.switchres.ini
```

With content like:

```ini
# Force a specific user mode, format: width x height (@ refresh is optional depending on setup)
# You can use 0 as a wildcard for width or refresh rate
user_mode 2560x240

# Disable interlaced modes entirely
interlace 0
```

---

## ✅ Final Notes

- This method disables dynamic resolution switching for **only the games inside that subfolder** (via Content Directory Override).
- After moving ROMs into new subfolders, **re-scan your game list** in EmulationStation if needed.
- You can reuse the same subfolder + override for multiple games:

```text
			   
/userdata/roms/psx/240_no_mode_switch/Game1.bin
/userdata/roms/psx/240_no_mode_switch/Game2.bin
```

---

This setup gives you granular control over which games switch modes — great for fine-tuning picky setups on AMD APUs with a DAC.
   
																											  


➡️ [Analog to digital (DAC)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Analog-to-digital-(DAC))
