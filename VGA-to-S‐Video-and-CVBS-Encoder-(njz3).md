# VGA to S-Video and CVBS Encoder (njz3)

The VGA to S-Video and Composite (CVBS) encoder developed by njz3 is based on the Analog Devices AD723. It is designed for native 15 kHz analog RGB sources, including PCs running Batocera with the CRT Script and Switchres.

The encoder is intended for CRT televisions without RGB SCART, Component (YPbPr) or VGA inputs, as well as users who prefer the visual characteristics of S-Video or Composite.

Unlike a scan converter, it encodes an already compatible RGB signal without digital scaling or frame buffering. It does not convert standard 31 kHz PC video modes into 15 kHz CRT modes.

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-PCB-Front.jpg" alt="Assembled njz3 AD723 encoder" width="650" />
  <br/><b>njz3 VGA to S-Video / CVBS Encoder</b>
</p>

> [!TIP]
> This is the preferred encoder for Batocera users requiring S-Video or Composite output, superseding the previous recommendation of the Antonio Villena encoder. Its improvements are particularly relevant to Composite and RF setups.

---

<details>
<summary>📚 Table of Contents (click to expand)</summary>

- [Why This Encoder Was Developed](#why-this-encoder-was-developed)
- [Features and Specifications](#features-and-specifications)
- [PCB Overview](#pcb-overview)
- [S-Video vs. Composite](#s-video-vs-composite)
- [Luma Trap and Dot Crawl Reduction](#luma-trap-and-dot-crawl-reduction)
- [PAL and NTSC Compatibility](#pal-and-ntsc-compatibility)
- [Power and Jumper Configuration](#power-and-jumper-configuration)
- [Connecting the Encoder to Batocera](#connecting-the-encoder-to-batocera)
- [Adjusting the Frequency Tuning](#adjusting-the-frequency-tuning)
- [Resolution Switching and Latency](#resolution-switching-and-latency)
- [Using the Encoder with Analog RF](#using-the-encoder-with-analog-rf)
- [Enclosure and Production](#enclosure-and-production)
- [Troubleshooting](#troubleshooting)
- [Availability](#availability)
- [Related Wiki Pages and Technical References](#related-wiki-pages-and-technical-references)

</details>

---

## Why This Encoder Was Developed

The project was initiated to address limitations in existing PC-focused VGA to S-Video and Composite encoders, particularly the need for a properly implemented Luma Trap and a practical way to fine-tune the colour subcarrier frequency to reduce visible dot crawl.

The objective was to obtain the cleanest possible Composite signal from a PC while retaining native CRT resolutions and low-latency analog video output.

njz3 developed the encoder with these requirements in mind. It provides separate PAL and NTSC frequency tuning controls, selectable colour standards and configurable input termination and sync options.

The intention is not to replace RGB or Component where these are preferred, but to provide a high-quality solution for S-Video, Composite and RF televisions.

## Features and Specifications

| Feature | Description |
| --- | --- |
| Encoder IC | Analog Devices AD723 (AD723ARU on the pictured board) |
| Input | Analog RGB via 15-pin VGA (DE-15) |
| Sync | RGBHV or RGBS, with appropriate configuration |
| Video output | S-Video (Y/C) and Composite (CVBS) |
| Connectors | 4-pin mini-DIN and RCA |
| Colour standard | Selectable PAL or NTSC |
| Input timing | Native standard-definition 15 kHz RGB |
| Typical modes | 240p / 480i or 288p / 576i, with compatible timings |
| Composite filtering | Luma Trap (Y-Trap) |
| Frequency tuning | Separate PAL and NTSC adjustable trimmers |
| Power | 5 V via USB-C or supported VGA pin 9 supply |
| RGB termination | Configurable 75-ohm input termination |
| Processing | Analog encoding without scaling or frame buffering |
| Audio | Video-only encoder |

The PCB revision shown in the photographs is marked `AD723 2026-05-05 by njz3`.

## PCB Overview

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-PCB-Render.png" alt="PCB design render showing connectors and configuration controls" width="750" />
  <br/><b>PCB design render</b>
</p>

| PCB marking | Function |
| --- | --- |
| VGA_IN | Analog RGB and sync input |
| USB5V | External 5 V power input |
| JVGA_VCC | Enables power from VGA pin 9 when available |
| VIDEO_SEL | PAL / NTSC selection switch |
| FREQUENCY TUNING - PAL | Fine adjustment for PAL |
| FREQUENCY TUNING - NTSC | Fine adjustment for NTSC |
| SVIDEO_OUT | S-Video output (Y/C) |
| AV_OUT | Composite output (CVBS) |
| J_VSYNC | Configuration for combined sync input |
| J_TERM | Input termination configuration |
| J_SA | Option for South American PAL variants |

<table>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-PCB-Back.jpg" alt="Rear PCB with configuration instructions" width="300" /><br/><b>Rear PCB and instructions</b></td>
<td align="center"><img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-Chip-Closeup.jpg" alt="AD723 chip and configuration components" width="300" /><br/><b>AD723 and configuration components</b></td>
</tr>
</table>

---

## S-Video vs. Composite

S-Video keeps the brightness (luma) and colour (chroma) information separate. Composite combines them into one video signal, making the result more dependent on the television's video decoder.

| Feature | S-Video | Composite |
| --- | --- | --- |
| Luma and chroma | Separate | Combined |
| Fine details | Generally sharper | Depends on filtering and TV decoder |
| Dot crawl and cross-colour | Greatly reduced | Can be visible |
| Dithering blending | Generally less pronounced | Often more pronounced |
| Conventional analog RF modulator | Requires Composite encoding | Compatible with suitable AV inputs |

S-Video is an excellent alternative for CRTs without RGB or Component. Composite is particularly useful for older televisions, RF modulators and games that benefit from analog dithering blending.

## Luma Trap and Dot Crawl Reduction

### What is a Luma Trap?

Fine luminance detail near the Composite colour subcarrier can be misinterpreted as colour by the television, producing false colours and rainbow patterns. The AD723 provides a YTRAP connection for an external notch filter that attenuates these luminance frequencies before the Composite signal is formed.

| Standard | Nominal colour subcarrier frequency |
| --- | ---: |
| NTSC (conventional) | 3.579545 MHz |
| PAL (conventional) | 4.433619 MHz |

The Luma Trap reduces cross-colour artifacts at the expense of some luminance detail around the notch. It affects the Composite output, not the separate S-Video luma output.

### Separate PAL and NTSC frequency tuning

The two frequency tuning trimmers allow fine adjustment of the colour subcarrier oscillator for the selected standard. Small differences in the relationship between source line timing and the colour subcarrier can affect the appearance and motion of Composite artifacts. Fine-tuning can help reduce visible dot crawl or shimmering.

These are two distinct improvements: the Luma Trap filters luminance near the subcarrier, while the tuning controls adjust the oscillator frequency. Neither guarantees complete removal of artifacts on every television.

For the underlying circuit theory, see the [AD723 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ad723.pdf), printed pages 17-18.

---

## PAL and NTSC Compatibility

The `VIDEO_SEL` switch selects the encoder's colour standard. The source must already produce suitable timings for that standard and the connected CRT.

| Typical mode | Timing family | Horizontal frequency (approx.) | Vertical rate (approx.) |
| --- | --- | ---: | ---: |
| 240p | NTSC | 15.7 kHz | 60 Hz |
| 480i | NTSC | 15.734 kHz | 59.94 fields/s |
| 288p | PAL | 15.6 kHz | 50 Hz |
| 576i | PAL | 15.625 kHz | 50 fields/s |

These are timing families, not fixed pixel widths or a guarantee of compatibility with every modeline.

> [!IMPORTANT]
> The rear PCB specifically notes that PAL timings are particularly strict with respect to HSync. Confirm the actual source timing and selected colour standard before attempting frequency adjustments.

The PAL / NTSC switch does not convert 50 Hz into 60 Hz or vice versa. The connected CRT must also support the selected colour standard. `J_SA` provides an option for South American PAL standards, which can require different clock frequencies and video timings. 

---

## Power and Jumper Configuration

### Powering the encoder

The encoder requires a 5 V supply. The rear PCB specifies two options:

- **USB-C:** Use a suitable external 5 V USB power supply with the VGA power jumper open.
- **VGA pin 9:** If a suitable 5 V supply is available on pin 9, close `JVGA_VCC` to power the encoder from VGA.

Not every VGA output or DisplayPort-to-VGA DAC provides suitable power on pin 9. Use external USB power if this is unknown.

> [!WARNING]
> Disconnect power before changing jumpers. Do not connect both power sources with the VGA power jumper closed unless the designer confirms that the specific revision supports this safely.

### Sync and termination options

| Jumper | Purpose |
| --- | --- |
| J_VSYNC | Configure for combined sync supplied on HSync instead of separate HSync and VSync |
| J_TERM | Remove the encoder's 75-ohm RGB input termination when required |
| J_SA | Configure the South American PAL option |

For a normal point-to-point RGBHV connection, retain the appropriate separate-sync configuration and input termination. Passively splitting RGB into two terminated inputs can reduce signal levels. Use a powered VGA distribution amplifier instead of removing termination arbitrarily.

These configuration pads may require soldering. Leave their original configuration unchanged unless required by your source. Refer to the instructions for your board revision for exact pad positions, solder settings and supported electrical sync levels.

---

## Connecting the Encoder to Batocera

### Native analog RGB output

Use a compatible native 15 kHz analog RGB signal from one of the following:

- Native VGA output from a compatible GPU.
- Analog DVI-I output using a suitable DVI-I to VGA adapter.
- DisplayPort output using a supported DisplayPort-to-VGA DAC.

See [Digital to Analog (DAC)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Digital-to-Analog-%28DAC%29) for supported output paths and DAC recommendations.

<pre>
Batocera PC (native 15 kHz RGB)
        |
        | VGA / DVI-I to VGA / DisplayPort-to-VGA DAC
        v
njz3 AD723 VGA to S-Video / CVBS Encoder
        |
        +---- S-Video (Y/C) ----> CRT S-Video input
        |
        +---- Composite (CVBS) -> CRT Composite input
</pre>

### Basic setup

1. Configure Batocera with the CRT Script for a suitable 15 kHz display and output. Do not send standard 31 kHz PC modes to a 15 kHz CRT.
2. Connect the native analog RGB output to the encoder's VGA input.
3. Select PAL or NTSC to match the source mode and television.
4. Connect S-Video or Composite to the corresponding television input.
5. Power the encoder using one of the supported 5 V power options.
6. Select the corresponding AV input on the CRT.

### Audio

The VGA connection from a PC does not carry audio. Connect the PC's audio output separately to the CRT, external speakers or the audio inputs of an RF modulator/transmitter.

### Multiple analog video connections

A powered VGA splitter can distribute the same native RGB signal to multiple devices. One branch can feed an RGB SCART interface, another a Component transcoder and another the AD723 encoder.

Where both encoder outputs are needed, use appropriate terminated connections. To feed multiple Composite devices, use a proper 75-ohm video distribution amplifier rather than a passive Y-splitter.

This allows a CRT with multiple suitable inputs to switch between different analog video connections without changing the PC's video mode.

---

## Adjusting the Frequency Tuning

The separate PAL and NTSC trimmers are fine frequency adjustments, not brightness or sharpness controls. If the picture is already stable and looks good, there is no need to adjust them.

If tuning is needed:

1. Confirm the correct native 15 kHz source timing and PAL/NTSC selection.
2. Use a direct Composite connection to the CRT before introducing RF equipment.
3. Display a test pattern with fine vertical lines or contrasting colour edges, for example using the 240p Test Suite.
4. Note the original trimmer position. Use a suitable non-conductive trimming tool to adjust only the control for the selected standard in very small increments.
5. Check for stable colour and reduced visible dot crawl. If colour lock worsens, return to the original setting.
6. Check other compatible modes and games before settling on an adjustment.

Avoid forcing the trimmer or touching surrounding components. Do not adjust anything inside the CRT television. 

---

## Resolution Switching and Latency

The encoder processes the incoming analog video without digital frame buffering, scaling or deinterlacing. This makes it suitable for Batocera's native-resolution approach and Switchres, including progressive and interlaced SD modes within the timing limits of the selected colour standard.

The encoder does not automatically change its physical PAL/NTSC selection when the source changes modes. The CRT may also need time to lock to the new signal. Compatibility with unusual arcade refresh rates and super resolutions depends on the complete video chain.


---

## Using the Encoder with Analog RF

The Composite output can also be connected to a conventional wired analog RF modulator or compatible wireless analog RF transmitter. This is particularly useful for older CRT televisions with only an analog antenna input.

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/TV100%20Transmitter-Gun.Smoke-NES.jpg" alt="Gun.Smoke on NES displayed on a CRT through the njz3 AD723 encoder and TV100 wireless analog RF transmitter" width="600" />
  <br/><b>Gun.Smoke (NES) running on Batocera through wireless analog RF</b>
  <br/>Native analog RGB → njz3 AD723 encoder → TV100 wireless RF transmitter → CRT television
</p>

The photograph shows the CRT receiving RF, rather than a direct RGB, S-Video or Composite connection. The quality of the original Composite signal is an important part of the result, along with the transmitter, reception conditions and television tuner.

Wireless RF is optional. A compatible wired RF modulator is also suitable for RF-only televisions. Follow applicable local regulations when using wireless RF equipment.

See [Wireless RF Broadcasting - Authentic Retro Gaming over Analog RF](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Wireless-RF-Broadcasting-Authentic-Retro-Gaming-over-Analog-RF) for more information.

---

## Enclosure and Production

<table>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-Production-Batch.jpg" alt="Batch of assembled njz3 encoder boards" width="420" /><br/><b>Assembled encoder boards</b></td>
<td align="center"><img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-Enclosure-Render.png" alt="3D enclosure design render" width="420" /><br/><b>Enclosure design render</b></td>
</tr>
</table>

The enclosure design is intended to protect the PCB during regular use. The image is a design render, not a photograph of a finished retail unit.

---

## Troubleshooting

| Symptom | Things to check |
| --- | --- |
| No picture | 5 V power, CRT input, native 15 kHz output, cable and sync configuration |
| Black-and-white picture | PAL/NTSC mismatch, incorrect HSync timing, CRT colour support or oscillator tuning |
| Rolling or unstable picture | Source modeline, sync format, polarity and colour standard |
| Dim or excessively bright image | RGB termination, incorrect levels or passive splitting |
| Dot crawl or rainbow patterns | Composite decoder, Luma Trap, source timing and frequency tuning |
| S-Video is monochrome | Y/C cable or adapter wiring, missing chroma signal or unsupported input |
| Temporary loss of picture when switching modes | CRT sync/colour lock, timing compatibility and selected standard |
| No sound | Connect PC audio separately |

If using an RF transmitter, try a direct S-Video or Composite connection first to isolate encoder issues from RF reception problems.

## Availability

The encoder has been assembled in batches. Purchase information, ordering links and revision-specific configuration instructions will be added here when available.

---

## Related Wiki Pages and Technical References

- [Batocera CRT Script Wiki](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/)
- [Digital to Analog (DAC)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Digital-to-Analog-%28DAC%29)
- [Recommended Adapters, Sync Solutions & Transcoders](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Recommended-Adapters,-Sync-Solutions-%26-Transcoders)
- [Wireless RF Broadcasting - Authentic Retro Gaming over Analog RF](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Wireless-RF-Broadcasting-Authentic-Retro-Gaming-over-Analog-RF)
- [Pseudo Transparency (Composite Blending) Shader](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Pseudo-Transparency-%28Composite-Blending%29-Shader)
- [Analog Devices AD723 product information](https://www.analog.com/en/products/ad723.html)
- [Analog Devices AD723 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ad723.pdf)

Special thanks to njz3 for developing the encoder and implementing the improvements requested for PC-based CRT gaming.

**No CRT Left Behind.**
