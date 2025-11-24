# ⚠️ **Warning: Work in progress!!**

# Steam Deck
A quick, field-tested guide to running **Batocera-CRT-Script** on the **Steam Deck** and outputting analog video to a CRT.

---

## TL;DR (what worked)

- ✅ **USB-C → VGA (Realtek RTD2166)**
  - **StarTech CDP2VGA3MBNL** — 3 m integrated cable  
    Also reported working: **CDP2VGAMM2MB** (2 m).  
    Use this to feed VGA → SCART or Component transcoders, or to a VGA→S-Video converter.

- ✅ **AR-glasses style USB-C splitters (power + video pass-through) — recommended.**  
  **Reason:** Confirmed in testing — standard **USB-C hubs with DP Alt Mode** failed to pass a **stable low dot-clock** path required for CRT timings. **Avoid DP Alt-Mode hubs** and use AR-glasses style splitters instead:
  - [AGFINEST USB-C to AR Glasses with Charging Adapter](https://www.amazon.com/dp/B0DMJFX528)
  - [VITURE USB-C to Glasses and Charging Adapter](https://www.amazon.com/dp/B0CGMGDK53)
  - [Ubrokeifixit (cheaper, untested)](https://www.amazon.com/Ubrokeifixit-Glasses-Converter-Charging-Adapter/dp/B0FNCWY58T/ref=sr_1_1)


- ❌ **Avoid** these USB-C hubs for CRT use (DisplayPort Alt Mode did not work in testing):
  - [StarTech 4-Port USB-C Hub (DP Alt Mode)](https://www.amazon.com/dp/B0CJCL2K8R)
  - [SABRENT Docking Station](https://www.amazon.com/dp/B0BTJYY8MD)

> Why: In practice, several “USB-C hubs with DP Alt Mode” failed to pass a stable low dot-clock path needed for CRT timings. Splitters made for **AR glasses** (power + video) were more reliable when paired with a **known-good USB-C→VGA (RTD2166)** cable.

---

## Known-good chains (examples)

1) **Steam Deck → StarTech USB-C→VGA (CDP2VGA3MBNL) → Antonio Villena VGA→S-Video → CRT**  
   Status: Works. Slight resolution-switch delay (typical of DP/USB-C DACs).

2) **Steam Deck → VITURE USB-C “glasses” splitter → StarTech USB-C→VGA (CDP2VGA3MBNL) → Rondo HD15-to-SCART → RetroTINK RGB2COMP → Component → CRT**  
   Status: Works. Stable after Switchres override tweaks (see below).

> Quick sanity check used: **Tekken 3** resolution-switch test. Expect a small mode-switch delay compared to native VGA/DVI-I.

---

## Switchres override on Steam Deck

Goal: Give low dot-clock modes a stable path and ensure proper parity rules on DCN hardware.

1) Copy the system default to the RetroArch override:  
   `cp /etc/switchres.ini /userdata/system/configs/retroarch/`

2) Edit the copy at `/userdata/system/configs/retroarch/switchres.ini`:

   **Set `dotclock_min` and test in small steps until you find the lowest stable value:**

`dotclock_min 2`

Then try, one at a time: **2, 4, 5, 6, 7, 8, 10, 12, 16, 20, 25**  
Keep the **lowest** value that locks cleanly on your chain.  
*Max dot clock floor used here is **25 MHz** → `dotclock_min 25`.*  
*With super-resolutions, using a slightly higher floor won’t hurt.*

**Confirm parity rule is present (Steam Deck = DCN):**

`interlace_force_even 1`


**Hierarchy reminder (most specific first):**  
`/userdata/system/configs/retroarch/config/<core_name>/switchres.ini`  
`/userdata/system/configs/retroarch/switchres.ini`  
`/etc/switchres.ini`

Use a per-core file if only certain cores need a different `dotclock_min`.


---

## Verify your build

Run these on the Deck:

- Show current resolution under X  
  `DISPLAY=:0 batocera-resolution currentResolution`

- Confirm DCN detection and parity decision in the 15 kHz build log  
  `grep -E 'Engine detect|Parity decision' /userdata/system/logs/BUILD_15KHz_Batocera.log`

- Ensure the parity rule exists in the effective INI you are using  
  `grep -n 'interlace_force_even' /etc/switchres.ini`

Expected snippets:  
- `Engine detect: ... DCN ...`  
- `Parity decision: interlace_force_even=1 (engine=DCN)`

---

## Troubleshooting

- **Black or rolling image at 240p/480i:**  
  Adjust `dotclock_min` in the **override** INI (`/userdata/system/configs/retroarch/switchres.ini`) by stepping through low values until you get a stable lock.  
  Try: **2, 4, 5, 6, 7, 8, 10, 12, 16, 20, 25** — keep the **lowest** value that locks cleanly.  
  *(Max floor used here is 25 MHz. With super-res, a slightly higher floor won’t hurt.)*

- **Sync OK in PSX or SNES but others unstable:**  
  Try per-core overrides at `/userdata/system/configs/retroarch/config/<core_name>/switchres.ini` with a slightly different `dotclock_min`.

- **No video via a USB-C hub or dock:**  
  Swap the hub for an **AR-glasses style splitter** (power + video) and keep the **StarTech CDP2VGA3MBNL** as the VGA DAC.

- **Long mode-switch pauses:**  
  Expected vs native analog. Harmless, just slower than DVI-I or VGA.

---

## Hardware links

- **StarTech USB-C→VGA (3 m, CDP2VGA3MBNL):**  
  Product: https://www.startech.com/en-us/display-video-adapters/cdp2vga3mbnl  
  Amazon: https://www.amazon.com/USB-VGA-Cable-Computer-Monitor/dp/B078MS23PL?th=1

- **AR-glasses splitters (recommended style):**  
  AGFINEST: https://www.amazon.com/dp/B0DMJFX528  
  VITURE: https://www.amazon.com/dp/B0CGMGDK53  
  Ubrokeifixit (untested): https://www.amazon.com/Ubrokeifixit-Glasses-Converter-Charging-Adapter/dp/B0FNCWY58T/ref=sr_1_1

- **Avoid (for CRT use):**  
  StarTech hub: https://www.amazon.com/dp/B0CJCL2K8R  
  SABRENT dock: https://www.amazon.com/dp/B0BTJYY8MD

---

## Notes from testing

- **Batocera:** v42 Stable  
- **CRT profile:** for example MS929  
- **Outcome:** First-try success. Mega Drive and SNES needed a small **dotclock** tweak.

---

## Screenshots

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/SteamDeck_DAC_1.JPG" width="200"/>
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/SteamDeck_DAC_2.JPG" width="200"/>
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/SteamDeck_DAC_3.JPG" width="200"/>

## Media

* Tekken 3 (YouTube)
<!-- YouTube with thumbnail (clickable) -->
<a href="https://www.youtube.com/watch?v=Xw7yK32Cqzw" target="_blank">
  <img src="https://img.youtube.com/vi/Xw7yK32Cqzw/maxresdefault.jpg" width="200" alt="Steam Deck CRT demo (YouTube)">
</a>

* Old Towers (YouTube)
<!-- YouTube with thumbnail (clickable) -->
<a href="https://www.youtube.com/watch?v=RfWe9zPikfU" target="_blank">
  <img src="https://img.youtube.com/vi/RfWe9zPikfU/maxresdefault.jpg" width="200" alt="Steam Deck CRT demo (YouTube)">
</a>

* Crystal Breakers (YouTube) 
<!-- YouTube with thumbnail (clickable) -->
<a href="https://www.youtube.com/watch?v=tI33k4pKSoQ" target="_blank">
  <img src="https://img.youtube.com/vi/tI33k4pKSoQ/maxresdefault.jpg" width="200" alt="Steam Deck CRT demo (YouTube)">
</a>


