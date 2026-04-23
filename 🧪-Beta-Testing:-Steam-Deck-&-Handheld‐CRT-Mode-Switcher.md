## Batocera v43 Dual Boot Beta Testing For Steam Deck HD/CRT Mode Switcher Support

> [!CAUTION]
> Batocera v43 is still in Beta and not reliable as your permanent build. The purpose of this wiki is to help inform the Batocera-CRT-Script devs if any issues arise. Please report bugs and unexpected behavior to [Discord: ##crt-x86_64](https://discord.com/invite/JXhfRTr) so they can be addressed.

A quick guide to running **Batocera-CRT-Script** on the **Steam Deck** and outputting analog video to a CRT. This guide covers hardware & software requirements including the Zen3 + x86_64 Dual boot installation and how to manage switching between portable handheld mode (using the Steam Deck's built-in screen) and CRT mode (outputting to an external CRT monitor).

> [!IMPORTANT]
> Zen3 + x86_64 Dual Boot is meant for those who wish to take advantage of switching
> between portable handheld and CRT mode. If you plan on using the Steam Deck to
> to display on a CRT exclusively, then skip to INSTALLING BATOCERA X84_64 (TBD). 

<!-- **Tutorial Video: Steam Deck on a CRT (YouTube)** -->
<!-- YouTube with thumbnail (clickable) -->
<!-- <a href="https://youtu.be/2d-T669848g" target="_blank"> -->
  <img src="https://img.youtube.com/vi/2d-T669848g/maxresdefault.jpg" alt="Steam Deck CRT demo (YouTube)">
<!-- </a> -->

## Hardware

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
> Docks with dual video outputs have been unsuccessful (such as [Steam Deck Docking Station](https://store.steampowered.com/steamdeckdock) & [M.2 Steam Deck Dock](https://www.amazon.com/dp/B0C2342FBB)). Additionally, USB-C Pass-Through ports cannot be used to transfer USB data, however a non-Pass-Through port can and additionally be used with another hub to expand I/O ports.

> [!TIP]
> While USB-C to DisplayPort adapters support DP Alt Mode and work well for CRT output, some USB-C hubs with DP Alt Mode may have issues passing stable low dot-clock paths required for CRT timings. For best results, use the recommended adapters we have provided.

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
> Both the official Zen3 and x86_64 Beta pages update frequent and will always have the latest butterfly build.

1. Go to **[Zen3 Beta](https://drive.google.com/drive/folders/1I_fp1vYpZege0mbklHtKL6bKLU3Jps-7)** & **[x86_64 Beta](https://drive.google.com/drive/folders/1l1CYcgIpGf6NwAb1z_AWIQXJQJAyPtsC)**
   - Download the file that ends with `.img.gz` for both
   - Optional: You can verify the MD5 checksum

2. `batocera-zen3-x86-64-v3-43` will the image you will flash onto your Steam Deck's hard drive. Flash the image by using your preferred app like [BalenaEtcher](https://etcher.balena.io/). `batocera-x86_64-43` will be used later during the Batocera-CRT-Script installation steps.
3. Install your drive onto the Steam Deck and power it on.

> [!TIP]
> You may need to go into the [Steam Deck Bios](https://www.youtube.com/watch?v=0GNr6kEI7zM&t=328s)
> in order to boot Batocera from your drive.


### Step 2: Install Batocera-CRT-Script

After Batocera is installed and running on your Steam Deck, follow the **[v43 Installation Guide](./v43-installation.md)** to install the Batocera-CRT-Script.

### Step 3: Configure HD/CRT Mode Switcher for Steam Deck

After CRT Script installation, follow the **[HD/CRT Mode Switcher Guide](./hd-crt-mode-switcher.md)** to set up and use the mode switcher. 

**Steam Deck-specific video output names:**
* **eDP-1** = Steam Deck built-in screen (HD Mode)
* **DP-1** = USB-C output via Display Port adapter (CRT Mode)

When configuring the Mode Switcher, select **eDP-1** for HD Mode and **DP-1** for CRT Mode.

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
- Edge cases you've discovered
- Performance observations

Thank you for beta testing the Steam Deck w/ HD/CRT Mode Switcher!
