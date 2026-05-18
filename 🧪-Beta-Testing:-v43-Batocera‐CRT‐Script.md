## Batocera-CRT-Script v43 Beta Testing

> [!CAUTION]
> Batocera v43 is finally out but the Batocera-CRT-Script is not. We need help Beta Testing. The purpose of this wiki is to help inform the Batocera-CRT-Script devs if any issues arise. We appreciate all the help we can get to make sure we are bullet proof. Please report bugs and unexpected behavior to [Discord: ##crt-x86_64](https://discord.com/invite/JXhfRTr) so they can be addressed. Thank you. 👾

A quick guide to running **Batocera-CRT-Script** v43 Beta

## Hardware

> [!IMPORTANT]
> During this stage it is preferred our Beta Testers are familiar with how
> the eco system and installation steps work. Always make sure you have read
> and understand your setup from the existing wiki docs.

---

## Software Installation

### Step 1: Download x86_64 Batocera

> [!CAUTION]
> **The Batocera-CRT-Script will NOT work with the new Zen3 aka Wayland image offered in v43. Switchres**
> **capabilities does not support. MAKE SURE YOU ARE INSTALLING THE CORRECT BUILD!!!**
>
> However if you plan on taking advantage of the HD/CRT Mode Switcher app, the new CRT-Script supports
> running Zen3 on your HD Monitor and X11 on your CRT (not at the same time). See Steam Deck installation steps below. It
> will be somewhat of similar installation steps.

1. Go to **[Batocera Linux](https://batocera.org/download)** and download the following
    - **Desktop PC, Laptop, NUC and Intel-based Apple Computers**
      - For Steam Deck owners see [🧪 Beta Testing: Steam Deck & Handheld‐CRT Mode Switcher](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/%F0%9F%A7%AA-Beta-Testing:-Steam-Deck-&-Handheld%E2%80%90CRT-Mode-Switcher) for installation steps.

2. Flash the image by using your preferred app like [BalenaEtcher](https://etcher.balena.io/).
3. Install your drive into the PC.
4. **Before powering it on make sure the output to your CRT is unplugged. Failure to do so could cause your HD screen to be blacked out on boot.**

### Step 2: Disable Black Out Screen

1. Once Batocera has fully booted and you see Emulation Station, press `START` to go into MAIN MENU.
2. Go to SYSTEM SETTINGS > VIDEO OUTPUT and assign it to your HD Output. You will see the screen black out and come back.
3. Exit back to the Emulation Station main page and now you will be able to plug in the output to your CRT without the screen turning back.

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
  - You'll be greeted with a welcome message.
  - Follow the onscreen instructions.
  - Once completed your PC will restart into CRT Mode.

> [!CAUTION]
> During the CRT Script onscreen instructions for selecting your output,
> if you are using a handheld device and see `eDP-1`, **DO NOT CHOOSE THAT OPTION**.
> That is the embedded screen of your device and not to your CRT.
  
### Step 4 (OPTIONAL): Configure HD/CRT Mode Switcher

After CRT Script installation, follow the **[HD/CRT Mode Switcher Guide](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/%F0%9F%A7%AA-Beta-Testing:-HD-CRT-Mode-Switcher)** to set up and use the mode switcher.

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

Thank you for beta testing!!!
