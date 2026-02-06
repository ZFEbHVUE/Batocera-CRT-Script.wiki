## **⚠️ WARNING:** Work in progress while we are in Beta Testing phase. Check out the current [Pull Request](https://github.com/ZFEbHVUE/Batocera-CRT-Script/pull/390) for more details.

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/hd_crt_switcher_image.png" />

## ⚠️ **CRITICAL DISCLAIMER** ⚠️

**USE THIS TOOL AT YOUR OWN RISK. WE ARE NOT RESPONSIBLE FOR DAMAGE TO YOUR EQUIPMENT.**

**CRT MONITOR SAFETY:**
- **A CRT MONITOR MUST NEVER BE TURNED ON DURING HD MODE!**
- **HIGH FREQUENCIES DURING HD MODE CAN PERMANENTLY DAMAGE YOUR CRT MONITOR!**
- **ONLY TURN ON YOUR CRT MONITOR WHEN IN CRT MODE AND AFTER BATOCERA HAS FULLY BOOTED.**
- **KNOW YOUR GEAR.**

---

## ⚠️ **IMPORTANT: Fresh Install Recommended** ⚠️

**It is highly recommended to test the HD/CRT Mode Switcher on a standalone fresh install of Batocera v42.**

Download Batocera v42: [https://batocera.org/download](https://batocera.org/download)

Testing on a fresh installation helps ensure:
- Clean state without conflicting configurations
- Accurate reproduction of any issues
- Easier troubleshooting if problems occur
- Better isolation of Mode Switcher-specific behavior

**If you have more than 1 hard drive with Batocera in your PC, boot partitions may clash causing your video output to not work as expected. Especially if you have an M.2 installed and trying to test Mode Switcher with a separate SATA drive. Rule of thumb is to only have a single drive installed.**

---

## What is the HD/CRT Mode Switcher?

The **HD/CRT Mode Switcher** is a beta feature that allows you to seamlessly switch between two display configurations:

- **HD Mode**: Standard Batocera configuration for modern displays (HDMI, DisplayPort, etc.)
- **CRT Mode**: CRT Script configuration for 15/25/31kHz CRT monitors

### Key Benefits

- **Seamless Switching**: Toggle between HD and CRT modes with one menu selection and reboot
- **State Preservation**: All configurations (emulator settings, video outputs, resolutions) are preserved and restored per mode
- **No Manual Reconfiguration**: Eliminates the need to manually reconfigure settings when switching displays
- **Prevents Black Screens**: Automatically handles video output selection to prevent display issues
- **Complete Isolation**: HD and CRT configurations are completely separate—no mixing between modes

### What Gets Switched?

The Mode Switcher manages:

- **Video Output**: Automatically selects the correct display output for each mode
- **Video Resolution**: Sets appropriate boot resolution (HD resolutions for HD Mode, CRT timings for CRT Mode)
- **Emulator Configurations**: Complete folder swapping for MAME, RetroArch, and EmulationStation configs
- **System Files**: Overlay file management (removed for vanilla Batocera in HD Mode, restored for CRT Mode)
- **Custom Binaries**: CRT Script custom binaries are backed up/restored per mode
- **Scripts**: CRT Script-specific scripts are preserved/removed per mode (user custom scripts always preserved)

---

## Prerequisites

1. **Batocera v42+** installed and running
2. **CRT Script installed** (Mode Switcher is only available after **"BETA" Batocera-CRT-Script installation**)
3. **SSH access** enabled on your Batocera system
4. **At least 2 video outputs connected** - **REQUIRED**
   - **Important:** A single output cannot be shared as both HD and CRT outputs at the same time
   - You must have at least 2 separate video outputs (e.g., DP-1 for HD, DP-2 for CRT)
   - Each mode requires its own dedicated output
5. **Dual display setup** (one HD display + one CRT monitor) - not required for handhelds like Steam Deck since HD Display is the device monitor.
   - Note: Even if you only have one physical display showing at a time, you still need 2 outputs configured
6. **Input device** for navigating the Mode Switcher UI:
   - **Keyboard** - Arrow keys, Enter, Esc/Tab for navigation
   - **Controller** - Controller buttons are mapped to keyboard keys

---

## Installation

### Step 1: Download the **BETA Batocera-CRT-Script** File

1. Download [Batocera-CRT-Script.zip](https://drive.google.com/file/d/13d0fZDr8r-oeTjfK93C7PYjk0uUdqmwI/view?usp=sharing)
2. Extract `Batocera-CRT-Script.zip` into a temporary folder on your PC

### Step 2: Transfer Files to Batocera & Install/Run Batocera-CRT-Script

Access Batocera over your network:  
📎 [Batocera Network File Transfer Guide](https://wiki.batocera.org/add_games_bios?s%5B%5D=transfer#add_games_bios_files_to_batocera)

Drag and drop the extracted `Batocera-CRT-Script` folder into `/userdata/system`  
*(Via SMB, you're already in `/userdata`)*

The folder structure should be: `/userdata/system/Batocera-CRT-Script/`

Connect via SSH:
📎 [Batocera SSH Guide](https://wiki.batocera.org/access_the_batocera_via_ssh)

In SSH terminal, run the following:

`cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v42.sh && ./Batocera-CRT-Script-v42.sh`

You'll be greeted with a welcome message.
Press Enter and follow the onscreen instructions.

Finally reboot to CRT Mode.

---

## Running the Mode Switcher

After installation, the Mode Switcher will be available in EmulationStation's CRT tools menu.

---

## Using the Mode Switcher

### First Run Warning

On first launch, you'll see a **critical safety warning** about CRT monitor safety. Read it carefully and select **"I UNDERSTAND"** to proceed. This warning will not appear again after you acknowledge it.

### Main Menu

The Mode Switcher will detect your current mode and show you the option to switch to the **other** mode:

- **If in CRT Mode**: You'll see "Switch to HD Mode"
- **If in HD Mode**: You'll see "Switch to CRT Mode"

**Navigation:**
- **Keyboard**:
  - Use **UP/DOWN** arrow keys to navigate
  - Press **Enter** to select/confirm
  - Press **Esc** or **Tab** to cancel/go back
- **Controller**:
  - Use **UP/DOWN** on D-pad or joystick to navigate
  - Press **B** button (mapped to Enter) to select/confirm
  - Press **A** button (mapped to Esc) to cancel

### Step-by-Step Usage Flow

#### 1. Select Target Mode

Choose whether to switch to HD Mode or CRT Mode from the main menu.

#### 2. Video Output Selection

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/mode_selector_output_setup_main.png" />

The Mode Switcher will detect all available video outputs and ask you to select one for the target mode.

**Understanding the Output Selection Dialog:**

The dialog displays three columns of information for each detected output:


- **DETECTED OUTPUT**: Lists the unique identifiers for video output ports that the system has detected. These are the names of the physical or logical display connectors available on your hardware.
  - Examples: `DP-1` (DisplayPort 1), `DP-2` (DisplayPort 2), `HDMI-1` (HDMI 1), `HDMI-2` (HDMI 2), `DVI-I-1` (DVI-I 1), `eDP-1` (embedded DisplayPort 1)

- **CONNECTED PORT**: Indicates whether a display device is physically connected to the corresponding output port.
  - Status: `connected` (display/cable is plugged in) or `disconnected` (no display detected)

- **CURRENT OUTPUT**: Shows the current operational status or assignment of the detected output.
  - `[DISABLED]` - Output is not currently configured for any mode
  - `[CURRENT HD]` - Output is currently configured for HD Mode
  - `[CURRENT CRT]` - Output is currently configured for CRT Mode
  - `[SELECTED FOR HD]` - Output has been selected for HD Mode (during current session)
  - `[SELECTED FOR CRT]` - Output has been selected for CRT Mode (during current session)

**⚠️ CRITICAL REQUIREMENT:**
- **A single output cannot be shared as both HD and CRT outputs at the same time**
- **You must have at least 2 separate video outputs connected** (e.g., DP-1 for HD Mode, DP-2 for CRT Mode)
- Each mode requires its own dedicated output - you cannot use the same output for both modes

**What to expect:**
- Outputs are marked with `[CURRENT HD]` or `[CURRENT CRT]` if they're already configured
- Outputs are marked with `[SELECTED FOR HD]` or `[SELECTED FOR CRT]` if you've just selected them
- The dialog shows connection status for each output
- A **RESCAN** option is available to rescan outputs if you've connected/disconnected displays or changed cables

**Important:** 
- If you've already configured VIDEO OUTPUT and VIDEO MODE in **ES MAIN MENU → SYSTEM SETTINGS**, those settings will be respected and backed up
- If VIDEO OUTPUT or VIDEO MODE are not configured, the Mode Switcher **will force you to make those selections** before allowing a mode switch
- This prevents black screen issues while giving you full control
- **Ensure you select different outputs for HD Mode and CRT Mode** - they cannot share the same output
- If outputs have changed (cables connected/disconnected), use the **RESCAN** option to refresh the output list

#### 3. Boot Resolution Selection (CRT Mode Only)

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/mode_selector_output_setup_boot.png" />

**Note:** This step will only appear if you have **not** configured VIDEO OUTPUT and VIDEO MODE in **ES MAIN MENU → SYSTEM SETTINGS**. If these are already configured, this step is skipped and your existing settings will be used.

When switching **to CRT Mode** and VIDEO MODE is not configured, you'll be asked to select a boot resolution from your `videomodes.conf` file.

**What to expect:**
- Only resolutions prefixed with `Boot_` are shown (e.g., `Boot_576i`, `Boot_480p`)
- These are safe resolutions that your CRT can display during boot
- Select the resolution that matches your CRT's capabilities

**Note:** If switching to HD Mode, this step is skipped (HD Mode uses standard HD resolutions).

#### 4. Confirmation Dialog

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/mode_selector_output_setup_confirm.png" />

You'll be asked to confirm the mode switch:

```
Are you sure you want to switch from [Current Mode] to [Target Mode]?

This will modify system files and require a reboot.
```

- Select **PROCEED** to continue
- Select **CANCEL** to abort

#### 5. Safety Disclaimer

**When switching TO CRT Mode:**
```
IMPORTANT SAFETY WARNING

Before proceeding, you MUST:
1. DO NOT IMMEDIATELY TURN ON YOUR CRT
2. Keep your CRT Monitor off until after BIOS boot

WARNING:
High frequencies during PC BIOS boot could DAMAGE your monitor!

Only turn on your monitor AFTER Batocera has fully booted.
```

**When switching TO HD Mode:**
```
CRITICAL: CRT MONITOR SAFETY

Before proceeding, you MUST:
1. TURN OFF YOUR CRT IMMEDIATELY BEFORE RESET
2. Keep it OFF during the whole duration of HD Mode

WARNING:
High frequencies during PC BIOS boot and HD Mode could DAMAGE your monitor!

Only turn on your monitor AFTER CRT Mode has been initialized and AFTER Batocera has fully booted.
```

**⚠️ READ THESE WARNINGS CAREFULLY ⚠️**

#### 6. Processing

The Mode Switcher will:
- Backup your current mode configuration
- Restore the target mode configuration
- Configure video outputs
- Save changes to overlay

You'll see progress messages during this process.

#### 7. Success Message

After successful switching, you'll see a completion message:

**CRT Mode:**
```
Successfully saved CRT Mode configs

REMEMBER:
- Keep monitor OFF during BIOS boot
- Turn on your monitor AFTER CRT Mode has been initialized and AFTER Batocera has fully booted

System will reboot now...
```

**HD Mode:**
```
Successfully saved HD Mode configs

System will reboot now...
```

#### 8. Reboot

The system will automatically reboot. After reboot, you should see your display on the selected output.

---

## Testing Steps

### Basic Functionality Tests

#### Test 1: Mode Detection
1. Run the Mode Switcher
2. Verify it correctly detects your current mode (HD or CRT)
3. Verify only the opposite mode option is shown

#### Test 2: CRT → HD Switch
1. Start in CRT Mode (after running CRT Script installation)
2. Run Mode Switcher
3. Select "Switch to HD Mode"
4. **If VIDEO OUTPUT and VIDEO MODE are already configured in ES MAIN MENU → SYSTEM SETTINGS:**
   - Verify those settings are respected and backed up
   - You should NOT be prompted to select outputs/resolutions
   - Skip to step 7
5. **If VIDEO OUTPUT and VIDEO MODE are NOT configured:**
   - You will be prompted to make these selections before proceeding
6. Select HD video output (e.g., `DP-1`)
7. Confirm and proceed
8. **Turn OFF CRT monitor immediately**
9. Wait for reboot
10. Verify HD display works
11. Verify CRT tools are in EmulationStation menu with only HD/CRT Mode Switcher

#### Test 3: HD → CRT Switch
1. Start in HD Mode (after switching from CRT Mode in Test 2)
2. Run Mode Switcher
3. Select "Switch to CRT Mode"
4. **VIDEO OUTPUT and VIDEO MODE should already be configured** (saved from Test 2):
   - Verify those settings are respected and backed up
   - You should NOT be prompted to select outputs/resolutions
   - Skip to step 6
5. **If VIDEO OUTPUT and VIDEO MODE are NOT configured** (edge case):
   - You will be prompted to make these selections before proceeding
   - Select CRT video output (e.g., `DP-2`)
   - Select boot resolution (e.g., `Boot_576i`)
6. Confirm and proceed
7. **Turn OFF CRT monitor** (if connected)
8. Wait for reboot
9. **After Batocera fully boots**, turn on CRT monitor
10. Verify CRT display works
11. Verify all CRT tools appear in EmulationStation menu


#### Test 4: Round-Trip Switch
1. HD → CRT → HD
2. Verify all settings are preserved correctly
3. Verify no config mixing between modes

### Configuration Preservation Tests

#### Test 5: Emulator Configs
1. Configure MAME settings in CRT Mode (e.g., TATE mode for vertical games)
2. Switch to HD Mode
3. Verify MAME configs are different in HD Mode
4. Switch back to CRT Mode
5. Verify original MAME configs are restored

#### Test 6: RetroArch Settings
1. Configure RetroArch in CRT Mode (e.g., `crt_switch_resolution=4`)
2. Switch to HD Mode
3. Verify RetroArch configs are different in HD Mode
4. Switch back to CRT Mode
5. Verify original RetroArch configs are restored

#### Test 7: Video Output Persistence
1. Switch to CRT Mode, select `DP-2`
2. Reboot
3. Verify `DP-2` is still active
4. Switch to HD Mode, select `DP-1`
5. Reboot
6. Verify `DP-1` is still active
7. Switch back to CRT Mode
8. Reboot
9. Verify `DP-2` is restored

#### Test 8: User Custom Scripts
1. Create a custom script in `/userdata/system/scripts/` (e.g., `my_custom_script.sh`)
2. Switch between HD and CRT modes
3. Verify your custom script persists in both modes
4. Verify CRT Script files (`first_script.sh`, `1_GunCon2.sh`) are removed/restored correctly

### Edge Case Tests

#### Test 9: Video Output Not Configured
1. Clear VIDEO OUTPUT and VIDEO MODE settings in ES
2. Run Mode Switcher
3. Verify forced selection UI appears
4. Verify you cannot proceed without selecting outputs

#### Test 10: Multiple Reboots
1. Switch modes multiple times
2. Reboot after each switch
3. Verify mode persists correctly
4. Verify no degradation or config corruption

### UI/UX Tests

#### Test 11: Input Device Navigation
1. Navigate Mode Switcher using keyboard:
   - Verify UP/DOWN arrow keys work
   - Verify Enter key selects/confirms
   - Verify Esc/Tab keys cancel
2. Navigate Mode Switcher using controller:
   - Verify UP/DOWN on D-pad/joystick works
   - Verify B button (mapped to Enter) selects
   - Verify A button (mapped to Esc) cancels
3. Verify all dialogs are keyboard and controller-friendly

#### Test 12: Error Handling
1. Try canceling at various steps
2. Verify graceful cancellation
3. Verify no partial state changes

#### Test 13: Game Carousel Theme Artwork

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/crt-tools-carousel-mode.jpg" />

To enable Game Carousel theme settings go to `MAIN MENU > USER INTERFACE SETTINGS > THEME CONFIGURATION > GAMELIST VIEW STYLE` and choose `GAMECAROUSEL`

1. In CRT Mode Navigate to EmulationStation's CRT tools menu
2. Verify that CRT tools now have artwork in Game Carousel theme:
   - **Marquee/Logo Art**: Custom logo images (`-logo.png`) displayed as marquee artwork for each tool
   - **Thumbnails**: Small preview images (`-thumb.png`) for quick visual identification
   - **Screenshots**: Full-size images (`-image.png`) showing tool interfaces and usage
3. Verify artwork is present for:
   - GunCon2 Calibration
   - CRT Grid Tool
   - CRT Geometry Adjustments
   - ES Centering & Scaling Tool
   - Scaling & Overlays For Portable Systems
   - HD/CRT Mode Switcher
4. Verify artwork displays correctly in both HD Mode and CRT Mode

---

## Troubleshooting

### Issue: Mode Switcher Not Found

**Symptoms:** Script not found or permission denied

**Solutions:**
1. Verify files are in correct location: `/userdata/system/Batocera-CRT-Script/`
2. Check file permissions: `chmod 755 mode_switcher.sh`
3. Verify CRT Script is installed first

### Issue: Black Screen After Switch

**Symptoms:** Display goes black after mode switch and reboot

**Solutions:**
1. Verify correct video output was selected
2. Check `batocera.conf` for `global.videooutput=` setting
3. Try switching back to previous mode
4. Check `/userdata/system/logs/BUILD_15KHz_Batocera.log` for errors

### Issue: Wrong Display Active

**Symptoms:** Mode switches but wrong display is active

**Solutions:**
1. Verify video output selection matches your physical setup
2. Check DRM sysfs: `ls /sys/class/drm/card*-*/status`
3. Manually set output in ES: **MAIN MENU → SYSTEM SETTINGS → VIDEO OUTPUT**
4. Re-run Mode Switcher with correct output

### Issue: CRT Tools Missing in CRT Mode

**Symptoms:** CRT tools don't appear in EmulationStation after switching to CRT Mode

**Solutions:**
1. Check if `es_systems_crt.cfg` exists: `/userdata/system/configs/emulationstation/es_systems_crt.cfg`
2. Verify file contains `emulatorlauncher` entries
3. Restart EmulationStation: `systemctl restart emulationstation`
4. Check logs: `/userdata/system/logs/BUILD_15KHz_Batocera.log`

### Issue: Configs Not Preserved

**Symptoms:** Emulator settings lost after mode switch

**Solutions:**
1. Check backup directory: `/userdata/Batocera-CRT-Script-Backup/mode_backups/`
2. Verify backups exist for both `hd_mode/` and `crt_mode/`
3. Check logs for backup/restore errors
4. Try manual restore from backup if needed

### Issue: User Custom Scripts Deleted

**Symptoms:** Your custom scripts are missing after mode switch

**Solutions:**
1. This should NOT happen - user custom scripts are preserved
2. Check if scripts are in backup: `/userdata/Batocera-CRT-Script-Backup/mode_backups/[mode]/userdata_configs/scripts/`
3. Restore from backup if needed
4. Report this as a bug if it occurs

### Issue: Can't Select Video Output

**Symptoms:** Output selection dialog shows no outputs or errors

**Solutions:**
1. Check DRM sysfs access: `ls -la /sys/class/drm/`
2. Verify you're running as root
3. Check system logs for DRM errors
4. Try manual output selection in ES first, then run Mode Switcher

### Issue: Only One Output Available

**Symptoms:** Only one video output detected, or trying to use same output for both modes

**Solutions:**
1. **CRITICAL:** A single output cannot be shared as both HD and CRT outputs at the same time
2. **You must have at least 2 separate video outputs connected** to use the Mode Switcher
3. Connect additional displays/outputs to your GPU/APU
4. Verify outputs are detected: `ls /sys/class/drm/card*-*/status`
5. If you only have one physical display, you still need 2 outputs configured (one for HD Mode, one for CRT Mode)
6. The Mode Switcher requires separate outputs for each mode - they cannot share the same output

---

## Reporting Issues

If you encounter bugs or issues during beta testing:

1. **Check the logs:**
   ```bash
   tail -100 /userdata/system/logs/BUILD_15KHz_Batocera.log
   ```

2. **Report to Discord channel:**
   - [Discord: ##crt-x86_64](https://discord.com/invite/JXhfRTr)

3. **Note your setup:**
   - Batocera version
   - GPU/APU model
   - Display outputs available
   - Current mode before issue
   - Target mode attempted


---

## Feedback

Your feedback is valuable! Please share:

- What works well
- What could be improved
- UI/UX suggestions
- Edge cases you've discovered
- Performance observations

Thank you for beta testing the HD/CRT Mode Switcher!
