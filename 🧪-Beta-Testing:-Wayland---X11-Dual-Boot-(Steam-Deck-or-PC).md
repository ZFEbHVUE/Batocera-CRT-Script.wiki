## Batocera v43 Dual Boot Beta Testing For Steam Deck or PC

> [!CAUTION]
> Batocera v43 is finally out but the Batocera-CRT-Script is not. We need help Beta Testing. The purpose of this wiki is to help inform the Batocera-CRT-Script devs if any issues arise. We appreciate all the help we can get to make sure we are bullet proof. Please report bugs and unexpected behavior to [Discord: ##crt-x86_64](https://discord.com/invite/JXhfRTr) so they can be addressed. Thank you. 👾

> [!IMPORTANT]
> This wiki are for those who wish to utilize the HD/CRT Mode Switcher
> CRT Tool application. For example being able to use a Steam Deck on
> the go in handheld mode but also a CRT at home. Or a PC HD Monitor
> to CRT Monitor and back.
>
> If you are planning on only using a CRT and nothing else, YOU WILL
> NOT INSTALL THE Zen3 BATOCERA IMAGE. [Follow these steps instead.](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/%F0%9F%A7%AA-Beta-Testing:-v43-Batocera%E2%80%90CRT%E2%80%90Script).

A quick guide to running **Batocera-CRT-Script** on both a **Steam Deck** or **PC** and outputting analog video to a CRT. This guide covers hardware & software requirements including the **Zen3 + x86_64 Dual Boot Installation** and how to manage switching between portable handheld mode (using the Steam Deck's built-in display) and CRT mode (outputting to an external CRT monitor).

<!-- **Tutorial Video: Steam Deck on a CRT (YouTube)** -->
<!-- YouTube with thumbnail (clickable) -->
<!-- <a href="https://youtu.be/2d-T669848g" target="_blank"> -->
<!-- <img src="https://img.youtube.com/vi/2d-T669848g/maxresdefault.jpg" alt="Steam Deck CRT demo (YouTube)">  -->
<!-- </a> -->

## PC Hardware Requirements

See [github.com/ZFEbHVUE/Batocera-CRT-Script](https://github.com/ZFEbHVUE/Batocera-CRT-Script)

## Steam Deck Hardware Requirements

> [!IMPORTANT]
> You need a minimum **two-step adapter chain**:
> 1. **USB-C → Display Port adapter** (first step)
> 2. **Display Port → VGA DAC** (second step)
>
> A single USB-C → VGA adapter will **NOT** work. You must use both adapters in sequence.

**The following devices have been fully tested and working**

### ✅ **USB-C → Display Port Adapters**

USB-C to DisplayPort adapters use **DisplayPort Alternate Mode (DP Alt Mode)** to transmit video signals from the Steam Deck's USB-C port. These dedicated adapters provide a stable path for the low dot-clock timings required for CRT output. We made sure to recommend adapters that provided a USB-C Pass-Through port for charging your Steam Deck.

> [!CAUTION]
> While USB-C to DisplayPort adapters support DP Alt Mode and work well for CRT output, some USB-C hubs with DP Alt Mode may have issues passing stable low dot-clock paths required for CRT timings.
>
> Docks with dual video outputs have been unsuccessful (such as [Steam Deck Docking Station](https://store.steampowered.com/steamdeckdock) & [M.2 Steam Deck Dock](https://www.amazon.com/dp/B0C2342FBB)). Additionally, USB-C Pass-Through ports cannot be used to transfer USB data, however a non-Pass-Through port can and additionally be used with another hub to expand I/O ports.
>
> **For best results, use the recommended adapters we have provided.**

- [StarTech.com - CDP2DP14UCPB](https://www.amazon.com/dp/B084DW7MJ2)
  - <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/startech_usbc_dp.jpg" width="400"/>
  - No additional ports (Which means you'll need Bluetooth Controller(s) and rely on Steam Deck WiFi)
- [BolAAzuL Multiport Adapter Dock](https://www.amazon.com/dp/B0DK11DPCH)
  - <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/BolAAzuL.jpg" width="400"/>
  - USB 2.0 (Can be used with another USB hub for more ports)
- [Cable Matters USB C Multiport](https://www.amazon.com/dp/B06Y5N3YCD)
  - <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cable_Matters_USB_Hub_Lite.png" width="400"/>
  - x2 USB 2.0
  - 1 GB Ethernet
- [Cable Matters 8-in-1 Dock](https://www.amazon.com/dp/B0BNW5GT6K)
  - <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cable_Matters_USB_Hub.jpg" width="400"/>
  - USB 3.2
  - USB 2.0
  - USB-C 3.2
  - 1 GB Ethernet
  - microSD card reader
  - SD card reader

### ✅ **Display Port → VGA DACs**

Must include **Realtek RTD2168/2166** chip which supports 15kHz CRT timings.

- [Cable Matters](https://www.amazon.com/dp/B005H3Q56I)
  - <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cable_Matters_DAC.jpg" width="400"/>
  - **⚠️ WARNING – DP to VGA DAC Compatibility:** The Cable Matters DisplayPort to VGA adapter (model 102026) is NOT compatible with VGA devices that rely on VGA Pin 9 for power. **This may damage incompatible devices.** [See more details](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Digital-to-Analog-(DAC)#-displayport-to-vga-dac--cable-matters-rtd21682166-model-102026). 
- [CableDeconn](https://www.amazon.com/dp/B0192Y9XSE)
  - <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cabledeconn.jpg" width="400"/>

---

## Next Step: VGA to CRT Connection

From here, the next device in your chain **depends on your CRT monitor's input type**. You may need an additional adapter or transcoder to convert the VGA signal to match your CRT's input:

* **SCART input** → VGA to SCART adapter/cable
* **Component (YPbPr) input** → VGA to Component transcoder
* **S-Video or Composite input** → VGA to S-Video/Composite transcoder
* **VGA input** → Direct connection (no additional adapter needed)

📚 For detailed information on recommended adapters, sync solutions, and transcoders, see:  
**[Recommended Adapters, Sync Solutions & Transcoders](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Recommended-Adapters,-Sync-Solutions-&-Transcoders)**

> [!NOTE]
> In total, you may need **up to 3 devices** for the complete chain:
> 1. USB-C → Display Port adapter (Required)
> 2. Display Port → VGA DAC (Required)
> 3. VGA → CRT input adapter/transcoder (depends on your monitor)

---

## Known-good chains (examples)

**Chain:** Steam Deck USB-C → USB-C to Display Port adapter → Display Port to VGA DAC → VGA → SCART/Component/S-Video transcoders → CRT

Example: **Steam Deck → USB-C to Display Port → Display Port to VGA DAC → VGA→SCART → CRT**  
Status: Works. Slight resolution-switch delay (typical of DP/USB-C DACs).

> Quick sanity check used: **Tekken 3** resolution-switch test. Expect a small mode-switch delay compared to native VGA/DVI-I.

---

## Software Installation

### Step 1: Download Zen3 & x86_64 Batocera v43 Beta

> [!IMPORTANT]
> Again, Zen3 + x86_64 Dual Boot is meant for those who wish to take advantage of switching
> between handheld and CRT mode. Batocera v42 x86_64 introduced screen tearing on
> the Steam Deck display and cannot be fixed.

1. Go to **[Batocera Linux](https://batocera.org/download)** and download **Steamdeck**
    - That even means you PC testers. This is the only way to get Zen3.

2. `batocera-zen3-x86-64-v3-43-20260430.img.gz` will be the image you will flash onto your hard drive. Flash the image by using your preferred app like [BalenaEtcher](https://etcher.balena.io/).
3. Install your drive onto your device.
4. **Before powering it on make sure your USB-C Output to your CRT is unplugged. Failure to do so will possibly cause your HD screen to be blacked out.**

> [!TIP]
> You may need to go into the [Steam Deck Bios](https://www.youtube.com/watch?v=0GNr6kEI7zM&t=328s)
> in order to boot Batocera from your drive.

### Step 2: Disable Black Out Screen

1. Once Batocera has fully booted and your see the Emulation Station main page press `START` to go into MAIN MENU.
2. Go to SYSTEM SETTINGS > VIDEO OUTPUT and assign it to your HD Output. For Steam Deck users that is eDP-1. You will see the screen black out and come back.
3. Exit back to the Emulation Station main page and now you will be able to plug in your USB-C Output to your CRT without the screen turning back.

### Step 3: Install Batocera-CRT-Script

1. Download [Batocera-CRT-Script.zip](https://drive.google.com/drive/u/1/folders/1RpxrTVKAODVSWXAK3YTYuVhAOwW7HlzO)
2. Extract `Batocera-CRT-Script.zip` into a temporary folder on your PC
3. Access Batocera over your network:
  - 📎 [Batocera Network File Transfer Guide](https://wiki.batocera.org/add_games_bios?s%5B%5D=transfer#add_games_bios_files_to_batocera)
  - Drag and drop the extracted `Batocera-CRT-Script` folder into `/userdata/system`
      - The structure should be: `/userdata/system/Batocera-CRT-Script/`

> [!TIP]
> *(Via SMB, you're already in `/userdata`)*

4. Connect via SSH:
  - 📎 [Batocera SSH Guide](https://wiki.batocera.org/access_the_batocera_via_ssh)
  - In SSH terminal, run the following:
    - `cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v43.sh && ./Batocera-CRT-Script-v43.sh`
  - You'll then be greeted with a welcome message.

> [!IMPORTANT]
> This is a two step process. You will be forced to add
> an x86_64 X11 build and requires 2 separate power cycles.
> PHASE 1 which is installing all the X11 boot configs then
> PHASE 2 which is running the CRT Script in X11 mode.

5. PHASE 1 - Zen3 Wayland + X11 Extract
  - The script will detect that your system is Zen3 Wayland. You will be given two choices
    - **OPTION A - Let this script download it** which will download x86_64 X11 directly from Batocera Linux
      - <a href="https://youtu.be/9RbhngYhCk0" target="_blank"><img src="https://img.youtube.com/vi/9RbhngYhCk0/0.jpg" alt="Download Video Demo"></a>
    - **OPTION B - Transfer the image yourself** which requires you to download **Desktop PC, Laptop, NUC and Intel-based Apple Computers** 
from [Batocera Linux](https://batocera.org/download) and put it in `/userdata`
      - <a href="https://youtu.be/wBMKV1cuVOY" target="_blank"><img src="https://img.youtube.com/vi/wBMKV1cuVOY/0.jpg" alt="Manual Video Demo"></a>
  - Once you have installed, it will run a quick MD5 check to make sure you are installing the supported version. Unsupported images will reject and exit.
  - The script will then begin Extracting X11 boot files to /boot/crt/. It may take 1 full minute or 2 to extract so be patient. This will extract all the necessary files in order for the Batocera-CRT-Script to work.
  - Once completed it will ask if you'd like to keep or trash `batocera-x86_64-43-2026XXXX.img.gz` to save room on your hard drive.
  - You will then be prompted that a shutdown is required.
  - Shutting down may take up to 30 seconds for the Steam Deck. This is a known issue with Batocera so get used to it. You'll know once the fan is completely off and the screen is black.

6. PHASE 2 - Install Batocera-CRT-Script
  - After you power on your device it will now be in X11 mode. SSH and run `cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v43.sh && ./Batocera-CRT-Script-v43.sh` again.
  - Follow the onscreen instructions and when asked `Enter the number of the output you like to use for CRT output` make sure you pick your CRT output. For Steam Deck pick DP-1. Do not pick eDP-1 because that is your Steam Decks embedded display.
  - Follow the rest of the onscreen instructions.
  - You will then be prompted that a shutdown is required.
  - Again, shutting down may take up to 30 seconds for Steam Deck.
  - Finally power on your device. Wait 1 minute and then turn on your CRT Monitor.

From here you should see Emulation Station on your CRT 🙌🏼. If you go to MAIN MENU > SYSTEM SETTINGS you will see that VIDEO OUTPUT & MODE are already set.
  
### Step 4: Configure HD/CRT Mode Switcher for Steam Deck

After CRT Script installation, follow the **[HD/CRT Mode Switcher Guide](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/%F0%9F%A7%AA-Beta-Testing:-HD-CRT-Mode-Switcher)** to set up and use the mode switcher. 

**Steam Deck-specific video output names:**
* **eDP-1** = Steam Deck built-in screen (HD Mode)
* **DP-1** = USB-C output via Display Port adapter (CRT Mode)

When configuring the Mode Switcher, select **eDP-1** for HD Mode and **DP-1** for CRT Mode.

💪🏼 **EXTRA: Steam Deck: Button combo to HD Mode (blind switch)**

On **Steam Deck** only, the CRT Script can offer an **optional path back to HD Mode using a physical button chord** (wired up through **Triggerhappy** / `multimedia_keys.conf`), so you do not have to open EmulationStation on the CRT when you cannot see the UI.

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/mode_selector_blind_watcher_setup.png" />

**Why this exists**

If the Deck boots in **CRT Mode** while you are **away from a CRT**, the built-in panel can stay **black**: CRT timings are not a usable signal for that LCD. The normal **HD/CRT Mode Switcher** is a **dialog-driven** tool and needs a working display, so without **SSH** or a CRT attached you could be stuck. This feature adds a **blind, controller-only** escape hatch: the watcher can see the chord soon after boot, and the script switches using **HD settings you already saved** the last time you used the switcher, with **rumble** so you know the reboot is coming even when you cannot see the screen.

**When it applies**

- **Hardware:** Steam Deck (handheld screen counts as the HD display; same dual-output idea as elsewhere in this guide).
- **Service:** The blind switch only works if **`crt_mode_switch_watcher`** is installed and **enabled** with the rest of the v43 CRT Script media-keys deploy (same installer pass that ships the watcher and `crt-mode-switch-combo`).
- **One-time setup through the switcher:** This combo is only meaningful after you have already used the **HD/CRT Mode Switcher** at least once in both directions: **CRT Mode → HD Mode**, then **HD Mode → CRT Mode** again. That round trip creates and validates the HD-side backups the blind script expects. If you have never completed that cycle, stick to **CRT TOOLS → HD/CRT Mode Switcher** for switching to HD.

**How to do it (button combo)**

Hold **all four** of these Deck controls **at the same time** for about **5 seconds** (keep them held; do not tap; It does not matter which order you press, the moment they are all held down it will start the count):

| Role in script | Typical Deck hardware |
|----------------|----------------------|
| **SELECT** | **View** button (above the left analog stick) |
| **START** | **Menu** button (above the right analog stick) |
| **L1** | Left shoulder |
| **L2** | Left trigger |

In **`evtest`**, these map to **`BTN_SELECT`**, **`BTN_START`**, **`BTN_TL`**, **`BTN_TL2`**. If your unit names differ, use `evtest` on the Deck gamepad node to confirm all four codes exist before relying on this in the field.

**How it feels**

- After the hold, the combo script takes a lock and waits; you should feel **haptic rumble** on the Deck **right before** the system shuts down for reboot into HD Mode. The rumble is a deliberate “you are about to shutdown” cue; if rumble is unavailable on your node, the script still proceeds after the hold.

**Safety**

- Same CRT rules as the rest of this page: **turn the CRT off before HD Mode and BIOS**, and do not power it on again until you are back in CRT Mode after a full Batocera boot.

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
- Edge cases you've discovered
- Performance observations

Thank you for beta testing the Steam Deck w/ HD/CRT Mode Switcher!
