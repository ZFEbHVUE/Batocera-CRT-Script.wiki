# RetroArch Run-Ahead and Input Lag Reduction

RetroArch includes several latency reduction features that can make games feel more responsive. This page explains what Run-Ahead does, the difference between Single Instance and Second Instance, and what is recommended for common arcade cores such as FinalBurn Neo and MAME.

This is especially useful for CRT users because a real CRT display already has extremely low display latency. Run-Ahead does not fix display lag. Instead, it reduces the internal delay inside the emulated game itself.

## What Run-Ahead Actually Does

Many games do not show a button press on the very next frame. Some games have 1, 2, 3 or more frames of built-in input delay before the action becomes visible on screen.

RetroArch Run-Ahead works by calculating frames ahead in the background and then showing the result closer to the moment the input was pressed.

In simple terms:

- CRT display lag = already very low
- Emulator/video sync lag = handled by settings like VSync, Hard GPU Sync, Frame Delay, etc.
- Internal game logic lag = what Run-Ahead is designed to reduce

So Run-Ahead is not a replacement for correct CRT SwitchRes setup, good VSync behavior, or proper emulator settings. It is an extra latency reduction feature that can help when a game itself has internal input delay.

## Where to Find the Setting

Inside RetroArch:

```text
Quick Menu > Latency
```

or:

```text
Settings > Latency
```

Common options include:

```text
Run-Ahead to Reduce Latency
Number of Frames to Run Ahead
Use Second Instance for Run-Ahead
Preemptive Frames
```

Exact naming can vary slightly depending on RetroArch version and Batocera version.

## Single Instance vs Second Instance

RetroArch Run-Ahead has two main operating modes:

```text
Single Instance
Second Instance
```

## Single Instance

Single Instance is usually the first mode you should try.

It works by using save states in RAM. RetroArch briefly runs hidden frames with audio and video muted, then shows the frame that should be visible after the input has been applied.

### Advantages

- Lower CPU usage than Second Instance
- Usually faster
- Best choice for many lightweight cores
- Recommended first test for most systems

### Disadvantages

- Depends heavily on clean and reliable save states
- Some cores may produce audio buzzing, glitches, or instability
- Not every core behaves correctly after rapid save/load operations

## Second Instance

Second Instance runs a second copy of the core silently in the background.

The primary core handles the normal gameplay/audio path, while the second core runs ahead and produces the video frame. This avoids some problems caused by repeatedly loading save states in the main core.

### Advantages

- Can avoid audio buzzing caused by save-state loading
- Can improve compatibility with some cores
- Recommended for some MAME use cases

### Disadvantages

- Higher CPU usage
- The system may effectively need to run the game twice
- Not automatically better
- Not supported or recommended for every core

## When Should You Use Second Instance?

Use Second Instance if:

- Single Instance causes audio buzzing
- Single Instance causes crackling or instability
- The core has save-state issues
- The core documentation specifically recommends Second Instance
- You are using MAME/current and want to test Run-Ahead

Do not use Second Instance just because it sounds more advanced. If Single Instance works correctly, it is often the better choice because it is lighter on CPU.

## How Many Frames Should You Use?

Do not blindly set Run-Ahead to a high value.

The correct number of frames depends on the game. Some games only need 1 frame. Some may need 2 or more. Too many frames can cause stutter, rollback effects, animation glitches, missing frames, or strange behavior.

A simple test method:

1. Launch the game.
2. Pause emulation.
3. Hold a direction or button.
4. Advance frame by frame.
5. Count how many frames pass before the action appears on screen.
6. The correct Run-Ahead value is usually that number minus 1.

Example:

```text
Action appears after 2 frame advances
2 - 1 = 1 frame of Run-Ahead
```

If the game feels strange, stutters when pressing buttons, or shows rollback-like behavior, lower the Run-Ahead value.

## Recommended Starting Point

For most users:

```text
Run-Ahead: Enabled
Number of Frames: 1
Second Instance: Disabled
Rewind: Disabled
```

Then test per game.

If it works correctly, leave it there.

If you get audio buzzing, crackling, or weird behavior, try:

```text
Run-Ahead: Enabled
Number of Frames: 1
Second Instance: Enabled
Rewind: Disabled
```

If performance drops or the game stutters, disable Second Instance again or disable Run-Ahead for that game/core.

## FinalBurn Neo / FBNeo

FinalBurn Neo has strong support for RetroArch latency reduction features.

The official Libretro documentation says that FBNeo widely supports input latency reduction and recommends:

```text
Run-Ahead Single Instance
Preemptive Frames
```

Important note:

```text
Run-Ahead Second Instance is not guaranteed for FBNeo.
```

This is because proper Second Instance support does not exist in standalone FBNeo in the same way.

### Recommended FBNeo Settings

For FBNeo, start with:

```text
Run-Ahead: Enabled
Number of Frames: 1
Second Instance: Disabled
Rewind: Disabled
```

or test:

```text
Preemptive Frames: Enabled
Rewind: Disabled
```

If your RetroArch/Batocera version supports Preemptive Frames, that is also recommended for FBNeo.

### FBNeo Warning

Avoid using Rewind together with Run-Ahead or Preemptive Frames if you notice problems. There have been reports of possible conflicts when Rewind is active at the same time.

Recommended:

```text
Rewind: Disabled
Run-Ahead: Enabled
```

or:

```text
Rewind: Disabled
Preemptive Frames: Enabled
```

## MAME / MAME Current

MAME has partial support for RetroArch latency reduction features.

The official Libretro arcade documentation says that MAME partially supports these features, with:

```text
Run-Ahead Second Instance recommended
```

### Recommended MAME Current Settings

For MAME/current, start by testing:

```text
Run-Ahead: Enabled
Number of Frames: 1
Second Instance: Enabled
Rewind: Disabled
```

If performance is not good enough, try disabling Run-Ahead or using another arcade core if the game is supported there.

MAME/current is usually more demanding than FBNeo, so Second Instance can require a stronger CPU.

## MAME 2003-Plus

MAME 2003-Plus documentation says Run-Ahead is supported when set to:

```text
Second Instance
```

However, the documentation also mentions known issues with Run-Ahead support.

### Recommended MAME 2003-Plus Settings

Test carefully:

```text
Run-Ahead: Enabled
Number of Frames: 1
Second Instance: Enabled
Rewind: Disabled
```

If you notice glitches, audio issues, broken behavior, or unstable gameplay, disable Run-Ahead for that game/core.

## Beetle PSX HW Warning

Be careful with Second Instance on some hardware-rendered cores.

For example, the Beetle PSX HW documentation says that using Run-Ahead with Second Instance will break the hardware renderer.

For PlayStation on CRT setups, software rendering is often the safer choice anyway, especially when using native-resolution CRT output or interlacing-related setups.

## Quick Core Recommendation Table

| Core | Recommended Method | Notes |
| --- | --- | --- |
| FinalBurn Neo | Single Instance or Preemptive Frames | Second Instance is not guaranteed |
| MAME/current | Second Instance | Partial support, higher CPU usage |
| MAME 2003-Plus | Second Instance | Supported, but known issues exist |
| Beetle PSX HW | Avoid Second Instance with hardware renderer | Can break hardware renderer |
| Lightweight 8/16-bit cores | Start with Single Instance | Test per game |
| Cores with audio buzzing | Try Second Instance | Only if Single Instance has issues |

## Practical CRT Advice

For Batocera CRT Script users, the best approach is:

1. First make sure CRT output and SwitchRes are working correctly.
2. Make sure the game is running at the correct resolution and refresh rate.
3. Use stable VSync/frame pacing settings.
4. Then test Run-Ahead if you want to reduce internal game lag even further.

Do not use Run-Ahead to hide a bad video mode, bad refresh rate, or broken sync setup.

## Batocera Usage Notes

Batocera can expose some RetroArch options through EmulationStation, depending on the system, emulator, core, and Batocera version.

For detailed testing, the safest method is usually to open RetroArch while the game is running and adjust the setting from:

```text
Quick Menu > Latency
```

Then save the setting as a game override or core override if needed.

Useful override types:

```text
Quick Menu > Overrides > Save Game Overrides
Quick Menu > Overrides > Save Core Overrides
Quick Menu > Overrides > Save Content Directory Overrides
```

Recommended approach:

- Use game overrides for games that need a specific Run-Ahead value
- Use core overrides only if you are sure the setting is good for that whole core
- Avoid global Run-Ahead settings unless you have tested carefully

## Safe Default Recommendation

For most arcade users:

### FBNeo

```text
Run-Ahead: Enabled
Frames: 1
Second Instance: Disabled
Rewind: Disabled
```

or:

```text
Preemptive Frames: Enabled
Rewind: Disabled
```

### MAME/current

```text
Run-Ahead: Enabled
Frames: 1
Second Instance: Enabled
Rewind: Disabled
```

### If You Are Unsure

Use this:

```text
Run-Ahead: Enabled
Frames: 1
Second Instance: Disabled
Rewind: Disabled
```

Then only enable Second Instance if the core needs it.

## Troubleshooting

### Audio buzzing or crackling

Try:

```text
Second Instance: Enabled
```

If that fixes it, the core may not behave cleanly after repeated save-state loading.

### Game stutters when pressing buttons

Try lowering the number of Run-Ahead frames.

Example:

```text
Frames: 2
```

change to:

```text
Frames: 1
```

### Game becomes unstable or glitches

Disable Run-Ahead for that game/core.

Some cores do not support it properly.

### CPU usage is too high

Disable Second Instance first.

Second Instance is more demanding because it runs a second copy of the core in the background.

### Rewind causes problems

Disable Rewind when using Run-Ahead or Preemptive Frames.

## Summary

Single Instance should usually be tested first. It is faster and lighter on CPU.

Second Instance is useful when Single Instance causes audio buzzing, instability, or when the core documentation recommends it.

For FBNeo, use Single Instance or Preemptive Frames.

For MAME/current, Second Instance is recommended.

For MAME 2003-Plus, Second Instance is required for Run-Ahead support, but there are known issues.

Always test per game. The correct Run-Ahead value is not universal.

## Sources

- RetroArch Run-Ahead:
  https://docs.libretro.com/guides/runahead/

- FinalBurn Neo Libretro documentation:
  https://docs.libretro.com/library/fbneo/

- Libretro Arcade Getting Started guide:
  https://docs.libretro.com/guides/arcade-getting-started/

- MAME 2003-Plus Libretro documentation:
  https://docs.libretro.com/library/mame2003_plus/

- Beetle PSX HW Libretro documentation:
  https://docs.libretro.com/library/beetle_psx_hw/
