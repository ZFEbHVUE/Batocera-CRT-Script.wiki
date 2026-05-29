## 🚧 WORK IN PROGRESS!!! 🚧

> [!CAUTION]
> **Unsupported Scan Rates & CRT Hardware Safety**
>
> During BIOS boot-up or when using unsupported video signals (e.g., out-of-range horizontal scan rates), CRT can experience **hard stress** on its deflection circuitry. In some older or lower-quality CRT displays, this may result in:
> - **Overheated or saturated flyback transformer**, horizontal deflection coil, or driver transistor
> - Potential **component burnout** (deflection ICs, coils, capacitors)
>
> **To minimize risk**:
> - Keep the CRT **powered off** or switched to another input during BIOS/boot sequences
> - Avoid feeding **non-CRT-safe signals** until Batocera has properly initialized safe modelines via Switchres

> [!IMPORTANT]
> **v43 introduces stricter installation requirements** to prevent black-screen issues. Some steps now require your CRT output to be **temporarily unplugged**. Follow the steps in exact order and do not deviate. Unlike v42, you cannot pick and choose—strict adherence to the guidelines is necessary.

---

## New in v43

Batocera v43 introduces significant new capabilities for CRT output:

### Installation Mode Options

You now have two installation paths:

- **X11 Exclusive:** Standard CRT-only setup (recommended for CRT-dedicated systems). Similar to v42 workflow.
- **Wayland + X11 Dual-Boot:** **(New in v43)** Run Wayland for HD output (on an external monitor or Steam Deck built-in display) AND X11 for CRT output, switching between them at boot. (Full steps included in this guide.)

### Key Differences from v42

| Feature | v42 | v43 |
|---------|-----|-----|
| X11 exclusive | Yes | Yes |
| Wayland/X11 dual-boot | No | Yes (new) |
| Black-screen prevention | Flexible | Strict step-by-step rules |
| CRT unplugging requirement | Not necessary | **Required for some steps** |
| Port selection | Fixed at install | Can be changed by rerunning |

---

## 📑 Table of Contents

1. [Port Capabilities](#port-capabilities-quick-reference)
2. [Recommended Installation Method](#-recommended-installation-method)
3. [Pre-Installation Checklist](#-pre-installation-checklist)
4. [X11 Exclusive Installation](#-x11-exclusive-installation)
5. [Dual-Boot Installation (Wayland + X11)](#-dual-boot-installation-wayland--x11)
6. [Troubleshooting](#troubleshooting)
7. [Summary](#summary-installation-steps-at-a-glance)

---

## Port Capabilities (Quick Reference)

- **Analog-capable outputs for CRT:** **VGA**, **DVI-I**
- **DisplayPort** → requires a **proper DP-to-VGA DAC**; recommended on supported AMD dGPUs/APUs and NVIDIA **nouveau**
- **HDMI / DVI-D** are **digital-only** (cannot natively output 15 kHz analog). They are fine as a **temporary install/SSH screen**, but not for the final CRT signal
- **NVIDIA proprietary driver:** custom modes are more restricted; results vary depending on driver limitations

> [!TIP]
> If your CRT is not displaying video, try these steps:
> 1. Make sure you actually **selected the correct port** in the script (the one your CRT is plugged into)
> 2. If you changed adapters/cables, **rerun the script** and pick the new port
> 3. An **EDID/dummy plug** on VGA, DVI-I, or DP can make detection smoother (not required, just helpful)

---

## 💻 Recommended Installation Method

It's still recommended to install the script via SSH, as it's the quickest and most convenient method, provided the PC is connected to the same network.

You **don't need a second PC for this**—your mobile phone or laptop can be used with an SSH client.

[📎 Batocera SSH Guide](https://wiki.batocera.org/access_the_batocera_via_ssh)

**Examples of SSH clients for iOS devices:**
- Blink Shell
- Termius
- a-Shell
- WebSSH

**Examples of SSH clients for Android:**
- ConnectBot
- JuiceSSH
- Termius
- Termux

---

## 📋 Pre-Installation Checklist

Before you begin, prepare the following:

- [ ] Batocera v43 x86_64 image (or Zen3 if planning dual-boot)
- [ ] USB drive or SSD to flash the image
- [ ] CRT display with appropriate cables/adapters
- [ ] Computer on the same network as Batocera
- [ ] SSH client installed (mobile phone or laptop)
- [ ] GPU/APU that supports analog CRT output (VGA, DVI-I, or DP with DAC)

### For Dual-Boot Setup (Wayland + X11)

- [ ] Zen3 image downloaded from batocera.org
- [ ] x86_64 X11 image downloaded from batocera.org (for OPTION B transfer)
- [ ] HD monitor or handheld device with built-in display for Wayland mode

---

## 🖥️ X11 Exclusive Installation

### Step 1: Flash Batocera v43

1. Download **Batocera v43** from [batocera.org/download](https://batocera.org/download)
   - Choose **Desktop PC, Laptop, NUC and Intel-based Apple Computers** (standard x86_64 build)

2. Flash the image using [BalenaEtcher](https://etcher.balena.io/) or similar

3. Install the drive into your PC

4. **Before powering it on, unplug the CRT output cable from your GPU.** Failure to do so may cause your HD temporary monitor to black out during boot.

### Step 2: First Boot (Disable Black-Screen During Initialization)

1. Power on your system **without the CRT connected**

2. Wait for Batocera to fully boot and reach **Emulation Station**

3. Press **START** to open the **Main Menu**

4. Navigate to: **SYSTEM SETTINGS > VIDEO OUTPUT**

5. Select your **HD temporary output** (e.g., HDMI, DVI-D, or the port connected to your temporary monitor)
   - You will see the screen blink and return
   - This initializes the HD output and prevents black-screen issues on the CRT

6. Exit back to **Emulation Station**

> **Why this step matters:** In v43, the initial VIDEO OUTPUT must be set to your temporary HD display first. Skipping this step may result in a black screen when you later connect the CRT.

### Step 3: Install the Batocera CRT Script

#### Option A: Installation via SSH (Recommended)

1. SSH into your Batocera system:
   ```bash
   ssh root@batocera.local
   ```
   (Default password: `linux`)

2. Run the CRT Script installation command:
   ```bash
   bash <(curl -Ls https://bit.ly/batocera-crt-script-v43 | sed 's/\r$//')
   ```

   Alternative command (direct link):
   ```bash
   bash <(curl -s https://pastebin.com/raw/[v43-link] | sed 's/\r$//')
   ```

3. Follow the onscreen prompts:
   - **Select your CRT output port** (e.g., VGA-1, DVI-I-1, DP-1 with DAC)
   - **Select a monitor profile** that matches your CRT
   - **Set resolution** to `640x480` or `768x576` (recommended)
   - **Set monitor rotation** to `None` / **NORMAL (0°)** (for horizontal setup)
   - **Skip ADVANCED CONFIGURATION** unless you know what these options do
   
   > For detailed information about each configuration step, see [How to CRT Script Configuration](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/How-to-CRT-Script-Configuration)

4. When prompted, the script will reboot your system

> 🛠️ **What this command does:** Downloads the latest v43 script, extracts it, sets permissions, backs up any existing config, and executes the installation.

#### Option B: Manual Installation

Use this if installing via file transfer over the network:

1. Press the **Code** button on the GitHub repo and choose **Download ZIP**

2. Extract `Batocera-CRT-Script-main.zip` into a temporary folder on your PC

3. Access Batocera over your network:
   [📎 Batocera Network File Transfer Guide](https://wiki.batocera.org/add_games_bios?s[]=transfer#add_games_bios_files_to_batocera)

4. Drag and drop the extracted `Batocera-CRT-Script` folder into `/userdata/system` (Via SMB, you're already in `/userdata`)

5. Connect via SSH:
   [📎 Batocera SSH Guide](https://wiki.batocera.org/access_the_batocera_via_ssh)

6. In SSH terminal, run:
   ```bash
   cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE
   chmod 755 Batocera-CRT-Script-v43.sh
   ./Batocera-CRT-Script-v43.sh
   ```

7. Follow the same onscreen prompts as Option A-3

---

### Step 4: Post-Installation Setup (Critical!)

> **⚠️ Important:** Do not skip these steps. They are essential to avoid black-screen issues and ensure safe CRT operation.

#### 🔌 After Script Completes: Proper Reboot

When the script finishes:

1. Press **Enter** to reboot the system
   - This ensures Batocera saves configuration changes properly
   - Skipping this may cause installation errors or overlay commit failures

2. **Keep your CRT unplugged during this reboot and BIOS sequence**
   - The default video output during BIOS may be unsafe for 15kHz-only displays
   - Wait until Emulation Station appears before proceeding

#### 🔁 First Boot After CRT Script Installation: Verify Settings

After rebooting, the CRT script has already automatically configured your system. On first boot:

1. Wait for **Emulation Station** to fully load

2. Press **START** to open **Main Menu**

3. Navigate to: **SYSTEM SETTINGS > HARDWARE**

4. **Verify** that **VIDEO OUTPUT** and **VIDEO MODE** are already set:
   - **VIDEO OUTPUT** should show your CRT port (e.g., VGA-1, DVI-I-1, or DP-1)
   - **VIDEO MODE** should show a `Boot_` prefixed mode matching your chosen resolution (e.g., `Boot_480i 1.0:0:0 15KHz 60Hz`)

> [!NOTE]
> The script automatically configures these settings during installation. You are verifying they were set correctly, not manually configuring them. If they look correct, no changes are needed.

#### If Settings Are Not Set

If VIDEO OUTPUT or VIDEO MODE are not configured:

1. Manually set **VIDEO OUTPUT** to your CRT port
2. Manually set **VIDEO MODE** to the appropriate Boot profile for your resolution:
   - **15kHz:** `Boot_480i 1.0:0:0 15KHz 60Hz` (640×480) or `Boot_576i 1.0:0:0 15KHz 50Hz` (768×576)
   - **31kHz:** `Boot_480i 1.0:0:0 31KHz 60Hz` (640×480)

#### Now Connect Your CRT

Once you've verified (or set) the VIDEO OUTPUT and VIDEO MODE:

1. Exit **System Settings** and return to **Emulation Station**

2. **Plug in your CRT cable** to the port configured in VIDEO OUTPUT

3. You should see the Emulation Station interface on your CRT

> **If you see a black screen on your CRT:**
> - Verify that the VIDEO OUTPUT setting matches the actual port your CRT is connected to
> - If incorrect, go back to SYSTEM SETTINGS > HARDWARE, correct the setting, and save
> - Your display should return after the setting change

---

## 🚀 Dual-Boot Installation (Wayland + X11)

> [!IMPORTANT]
> The Dual-Boot mode allows you to run **Wayland on an HD monitor** (or Steam Deck built-in display) **and X11 on a CRT**, switching between them at boot. This is ideal for:
> - Steam Deck owners who want handheld mode and CRT mode
> - PC users with both an HD monitor and CRT display **who plan to use the HD/CRT Mode Switcher**
> - Portability: use your device as a handheld or portable system, then dock it to a CRT
>
> **PC users:** If you are **not planning to use the Mode Switcher** (i.e., you'll just pick one mode and stay in it), use the **X11 Exclusive Installation** instead. Dual-Boot adds unnecessary complexity if you won't be switching between Wayland and X11.
>
> **If you are planning on using ONLY a CRT and nothing else, use the X11 Exclusive Installation above instead.**

### Dual-Boot Hardware Requirements

#### PC Requirements

Same as standard installation (see [Recommended Installation Method](#-recommended-installation-method) section)

#### Handheld/Portable Device Requirements

For handheld devices like **Steam Deck**, **ROG Ally**, and other portable systems with USB-C and DisplayPort Alt Mode support:

You will need adapter(s) to connect your handheld device's USB-C output to your CRT. DisplayPort Alt Mode support is required.

> **For complete adapter chain details, compatibility lists, and device-specific information, see [HowTo_Handheld_Devices.md](HowTo_Handheld_Devices.md)**

Key points:
- Most modern handheld devices support **DisplayPort Alt Mode over USB-C**
- A multi-step adapter chain is required (USB-C → DisplayPort → VGA → CRT)
- Refer to the handheld devices guide for specific adapter recommendations and working chains

### Dual-Boot Software Installation

#### Step 1: Download Zen3 & x86_64 Batocera v43

> [!IMPORTANT]
> Dual-Boot is meant for those who wish to take advantage of switching between handheld and CRT mode. Batocera v42 x86_64 introduced screen tearing on the Steam Deck display and cannot be fixed.

1. Go to **[Batocera Linux](https://batocera.org/download)** and download:
   - **Zen3 image** (Steam Deck, handheld, or PC with Wayland)
   - **x86_64 image** (Desktop PC, Laptop, NUC for X11 CRT mode)
   - For Steam Deck owners, you only need the Steamdeck download option

2. Flash the **Zen3 image** using [BalenaEtcher](https://etcher.balena.io/) or similar

3. Install the drive into your device

4. **Before powering it on, unplug the USB-C or other output to your CRT.** Failure to do so may cause your HD screen to black out.

> [!TIP]
> **Steam Deck Users:** You may need to go into the [Steam Deck BIOS](https://www.youtube.com/watch?v=0GNr6kEI7zM&t=328s) to boot Batocera from your drive.

#### Step 2: Disable Black-Out Screen

1. Once Batocera has fully booted and you see the **Emulation Station** main page, press **START** to go into **Main Menu**

2. Go to **SYSTEM SETTINGS > VIDEO OUTPUT** and assign it to your **HD Output**
   - For Steam Deck users, this is **eDP-1** (the built-in display)
   - You will see the screen blink and come back

3. Exit back to the **Emulation Station** main page
   - Now you will be able to plug in the output to your CRT without the screen turning black

#### Step 3: Install Batocera-CRT-Script

##### Option A: Installation via SSH (Recommended)

1. SSH into your Batocera system:
   ```bash
   ssh root@batocera.local
   ```
   (Default password: `linux`)

2. Run the CRT Script installation command:
   ```bash
   bash <(curl -Ls https://bit.ly/batocera-crt-script-v43 | sed 's/\r$//')
   ```

   Alternative command (direct link):
   ```bash
   bash <(curl -s https://pastebin.com/raw/[v43-link] | sed 's/\r$//')
   ```

3. The script will detect that your system is **Zen3 Wayland** and present two options:

   **OPTION A - Let this script download the x86_64 X11 image**
   - The script will download x86_64 X11 directly from Batocera Linux
   - [![Download Video Demo](https://img.youtube.com/vi/9RbhngYhCk0/0.jpg)](https://youtu.be/9RbhngYhCk0)
   
   **OPTION B - Transfer the x86_64 X11 image yourself**
   - Download both files from [Batocera Linux](https://batocera.org/download):
     - **Desktop PC, Laptop, NUC and Intel-based Apple Computers** image (`batocera-x86_64-43-*.img.gz`)
     - **MD5 checksum file** (`batocera-x86_64-43-*.img.gz.md5`)
   - Transfer both files to `/userdata` on your Batocera device
   - The script will verify the MD5 checksum and then extract the image for dual-boot
   - [![Install Video Demo](https://img.youtube.com/vi/wBMKV1cuVOY/0.jpg)](https://youtu.be/wBMKV1cuVOY)

##### Option B: Manual CRT Script Transfer (Alternative to SSH)

If you prefer to manually transfer the CRT Script files instead of using SSH, you can:

1. Download the CRT Script via the bash command on a PC:
   ```bash
   bash <(curl -Ls https://bit.ly/batocera-crt-script-v43 | sed 's/\r$//')
   ```
   Or extract from the GitHub repository and get the `Batocera-CRT-Script` folder

2. Extract/prepare the `Batocera-CRT-Script` folder

3. Access Batocera over your network via SMB:
   [📎 Batocera Network File Transfer Guide](https://wiki.batocera.org/add_games_bios?s%5B%5D=transfer#add_games_bios_files_to_batocera)

4. Drag and drop the `Batocera-CRT-Script` folder into `/userdata/system` (Via SMB, you're already in `/userdata`)

5. Then proceed with SSH to run the script:
   ```bash
   cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE
   chmod 755 Batocera-CRT-Script-v43.sh
   ./Batocera-CRT-Script-v43.sh
   ```

**Note:** The dual-boot process will still use OPTION A or OPTION B (from Step 3 above) to obtain the x86_64 X11 image and MD5 file. This manual transfer is only for the CRT Script itself.

#### Step 4: PHASE 1 - Zen3 Wayland + X11 Extract

The script will now extract the x86_64 X11 boot configuration. Follow the onscreen prompts:

1. If you chose **OPTION A**, the script will download and validate the x86_64 X11 image
   - It will run an MD5 check to ensure you have a supported version
   - Unsupported images will be rejected and the script will exit

2. The script will begin extracting X11 boot files to `/boot/crt/`
   - **This may take 1-2 minutes—be patient**
   - This extracts all necessary files for the CRT Script to work

3. After extraction, you'll be asked if you want to **keep or delete** the downloaded image to save storage space
   - Delete it unless you plan to reinstall later

4. You will be prompted that a **shutdown is required**
   - Shutting down may take up to 30 seconds (Steam Deck shutdown is slower, this is normal)
   - Wait until the fan is completely off and the screen is black

#### Step 5: PHASE 2 - Install Batocera-CRT-Script for X11 CRT Mode

After shutdown, power on your device. It will now boot in **X11 mode**. Follow these steps:

1. SSH back into your Batocera system:
   ```bash
   ssh root@batocera.local
   ```

2. Run the CRT Script again:
   ```bash
   cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE
   chmod 755 Batocera-CRT-Script-v43.sh
   ./Batocera-CRT-Script-v43.sh
   ```

3. Follow the onscreen instructions for configuring your CRT output:
   - When asked `Enter the number of the output you like to use for CRT output`:
     - **For handheld devices:** Select the correct USB-C/DisplayPort output (typically **DP-1**)
     - **DO NOT select eDP-1** (that is your handheld device's embedded display)
   - Select a monitor profile for your CRT
   - Set resolution to `640x480` or `768x576` (recommended)
   - Set monitor rotation to `None` / **NORMAL (0°)**
   - Skip ADVANCED CONFIGURATION unless you know what these options do
   
   > For detailed information about each configuration step, see [How to CRT Script Configuration](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/How-to-CRT-Script-Configuration)

4. Follow the remaining onscreen instructions

5. You will be prompted that a **shutdown is required**
   - Again, shutting down may take up to 30 seconds for handheld devices

6. After shutdown, power on your device
   - Wait 1 minute for the system to fully initialize
   - Then turn on your CRT Monitor

7. You should now see **Emulation Station** on your CRT

> **Verify the configuration:** Go to **MAIN MENU > SYSTEM SETTINGS**. You should see that **VIDEO OUTPUT** and **VIDEO MODE** are already set.

### Dual-Boot: HD/CRT Mode Switching

After CRT Script installation, you can now switch between **HD Mode** (Wayland) and **CRT Mode** (X11) at boot.

#### Video Output Names (Handheld Devices)

- **eDP-1** = Handheld built-in screen (HD Mode / Wayland)
- **DP-1** = USB-C DisplayPort output (CRT Mode / X11)

> For complete handheld device information, output names, and troubleshooting, see [HowTo_Handheld_Devices.md](HowTo_Handheld_Devices.md)

#### Switching Between Modes

Use the **HD/CRT Mode Switcher** tool in Emulation Station:
1. Go to **CRT TOOLS > HD/CRT Mode Switcher**
2. Select your desired mode (HD or CRT)
3. The system will reboot into that mode

#### Handheld Device: Button Combo to HD Mode (Blind Switch)

On **handheld devices** (particularly Steam Deck), you can optionally enable a **physical button chord** to switch back to HD Mode without seeing the UI. This is useful if your device boots in CRT Mode while you're away from a CRT.

**How to use it:**

Hold **all four** of these controls **at the same time** for about **5 seconds** (keep them held; do not tap):

| Role in script | Hardware location |
|----------------|------------------|
| **SELECT** | View button (handheld-specific) |
| **START** | Menu button (handheld-specific) |
| **L1** | Left shoulder |
| **L2** | Left trigger |

After the hold, you should feel **haptic feedback** (if available) right before the system shuts down and reboots into HD Mode. This is your signal that a reboot is starting.

> **One-time setup requirement:** This blind switch only works after you have used the **HD/CRT Mode Switcher** at least once in both directions: **CRT Mode → HD Mode**, then **HD Mode → CRT Mode** again. That round trip creates and validates the HD backups the blind script expects.

**Why this exists:**

If the handheld device boots in **CRT Mode** while you are **away from a CRT**, the built-in display can stay **black**: CRT timings are not a usable signal for that LCD. The normal HD/CRT Mode Switcher is dialog-driven and needs a working display, so without SSH or a CRT attached you could be stuck. This feature adds a **blind, controller-only** escape hatch.

#### Safety Reminder

- **Always turn the CRT off before switching to HD Mode**
- **Always turn the CRT off during BIOS or boot sequences**
- Do not power on the CRT again until you are back in CRT Mode after a full Batocera boot

---

## 🔁 Changing Your CRT Output Port (After Installation)

If you need to move the CRT cable to a different port:

1. SSH into Batocera and run the CRT Script again:
   ```bash
   /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE/./Batocera-CRT-Script-v43.sh
   ```

2. Select the new output port when prompted

3. The script will update your configuration automatically

4. Reboot and verify the new port is working

---

## 🔀 Installation Methods Comparison

| Method | Pros | Cons |
|--------|------|------|
| **SSH curl** | Fast, remote-friendly, no file handling | Requires network access |
| **Manual upload** | Works offline (after transfer), gives full control | Slower, more steps involved |

**Recommendation:** Use SSH curl if possible—it's the fastest and least error-prone.

---

## Special Instructions for Specific Hardware

### AMD R9 380 and Similar (Analog Output Detection)

If your AMD GPU doesn't initially detect analog outputs (DVI-I/VGA):

1. Run the script once using one of the commands above
   - This will re-enable analog output functionality
   - You'll be asked to reboot

2. After reboot, rerun the script to continue with full CRT setup:
   ```bash
   /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE/./Batocera-CRT-Script-v43.sh
   ```

3. Now proceed with full CRT configuration

### Steam Deck or Handheld Dual-Boot

For Steam Deck or handheld devices with dual-boot (Wayland + X11):

- See [Dual-Boot Installation](#-dual-boot-installation-wayland--x11) section above for complete instructions
- Key differences: two-phase installation (Zen3 extraction + X11 CRT setup), DP-1 output, eDP-1 for built-in display

---

## Troubleshooting

### Black Screen After Connecting CRT

**For X11 Exclusive Installation:**

Solution: Follow **Step 4** of the X11 section above precisely—specifically, do not connect your CRT until you have:
1. Rebooted after script completion
2. Set VIDEO OUTPUT to the correct CRT port
3. Set VIDEO MODE to the appropriate Boot profile

**For Dual-Boot Installation:**

Solution: Ensure you completed PHASE 2 and configured VIDEO OUTPUT and VIDEO MODE in X11 mode before connecting the CRT.

### No Output on CRT at All

- Verify the port selection during script installation matches your actual CRT cable connection
- Try rerunning the script and selecting a different port
- Use an EDID/dummy plug on the analog output to help OS detect the display

### Script Installation Errors or Overlay Commit Failures

- Ensure you pressed **Enter** to reboot after script completion
- If the overlay didn't commit, SSH in and verify the installation manually:
  ```bash
  ls -la /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE/
  ```

### Dual-Boot: Stuck in Black Screen Unable to Switch Modes

If you're using a handheld device and boot into CRT Mode without a CRT connected:

1. The built-in display will appear black (CRT timings don't work on LCD)
2. If you have configured the blind button combo, hold **SELECT + START + L1 + L2** for 5 seconds to reboot into HD Mode
3. Alternatively, SSH in and manually edit the boot configuration, or use USB recovery
4. See [HowTo_Handheld_Devices.md](HowTo_Handheld_Devices.md) for device-specific troubleshooting

### Issues During Beta Testing

1. Check the installation logs:
   ```bash
   tail -100 /userdata/system/logs/BUILD_15KHz_Batocera.log
   ```

2. Report issues to [Discord: ##crt-x86_64](https://discord.com/invite/JXhfRTr) with:
   - Batocera version
   - GPU/APU model
   - Display outputs available
   - Installation type (X11 Exclusive or Dual-Boot)
   - Steps that failed
   - Full error message or log excerpt

---

## Summary: Installation Steps at a Glance

### X11 Exclusive

1. Flash v43 and power on WITHOUT CRT connected
2. Set VIDEO OUTPUT to HD monitor in Emulation Station
3. Run CRT Script via SSH or manual transfer
4. Select CRT output port and configuration profile
5. Reboot when script completes (keep CRT unplugged)
6. Set VIDEO OUTPUT & VIDEO MODE in Emulation Station to CRT settings
7. Connect your CRT and verify display appears

### Dual-Boot (Wayland + X11)

1. Flash Zen3 image and power on WITHOUT CRT connected
2. Set VIDEO OUTPUT to HD output (eDP-1 for Steam Deck) in Emulation Station
3. Run CRT Script via SSH or manual transfer
4. Choose Option A (download) or Option B (transfer) for x86_64 X11 extraction
5. Let script extract X11 boot files to `/boot/crt/` and shutdown (Phase 1)
6. Power back on in X11 mode, run CRT Script again
7. Select CRT output (DP-1 for Steam Deck) and configuration profile (Phase 2)
8. Reboot when script completes
9. Verify VIDEO OUTPUT & VIDEO MODE are set
10. Connect CRT and verify display appears
11. Optionally configure HD/CRT Mode Switcher and blind button combo

---

## Next Steps After Installation

- **Explore Emulation Station** and configure your game libraries
- **Test mode switching** (Dual-Boot only) using CRT TOOLS > HD/CRT Mode Switcher
- **Report feedback** to [Discord: ##crt-x86_64](https://discord.com/invite/JXhfRTr)
- Check [Batocera Wiki](https://wiki.batocera.org/) for additional configuration options
- See the [Batocera-CRT-Script GitHub](https://github.com/ZFEbHVUE/Batocera-CRT-Script) for updates and documentation

---
