

## Forcing Super Resolution for Specific Games in a sub-folder for RetroArch

1. Create a new sub-folder in `/userdata/roms/psx/`
   - Name the folder `super_res`

2. Place the games you want to force a super resolution for in this folder:
   - `/userdata/roms/psx/super_res`

3. Select the core in Emulation Station for that game:
   - **Core:** PCSX-ReARMed

4. Start the game from Emulation Station

5. Open the Quick Menu with [HOTKEY] + South button or Shift+F1

6. Go to **Override -> Save Content Directory Override**

7. Exit out from the emulator and go into the newly created folder named in this example `PCSX-ReARMed` in the folder:
   - `/userdata/system/configs/retroarch/config/PCSX-ReARMed/`

8. Here, you will find a file named:
   - `/userdata/system/configs/retroarch/config/PCSX-ReARMed/super_res.cfg`

9. Edit and delete the content of that file so it is blank, then save it.

10. Copy `switchres.ini` from `/etc/`:
    - From the terminal type:  
      `cp /etc/switchres.ini /userdata/system/configs/retroarch/config/PCSX-ReARMed`

11. Rename the copied file to:
    - `super_res.switchres.ini`

12. Edit the file and change:
    - `dotclock_min 0`  
    To:  
    - `dotclock_min 25`

This will trigger the super resolution 2560.


# Individual Geometry Adjustments for Specific Games in a sub-folder for RetroArch

To make geometry adjustments for specific games in RetroArch, follow these steps:

### 1. Create a New Folder
- Create a new sub-folder under `/userdata/roms/psx/` and name it `capcom`.

### 2. Place the Games
- Place the games you want to adjust the geometry for into the `capcom` folder:
  - `/userdata/roms/psx/capcom`

### 3. Select the Core in Emulation Station
- Select the **Core:** `PCSX-ReARMed` for the game in Emulation Station.

### 4. Start the Game
- Start the game from Emulation Station.

### 5. Open the Quick Menu
- Open the Quick Menu with `[HOTKEY] + South button` or `Shift+F1`.

### 6. Save Content Directory Override
- Go to **Override -> Save Content Directory Override**.

### 7. Exit the Emulator
- Exit the emulator and go to the newly created folder. In this example, the folder will be `PCSX-ReARMed`:
  - `/userdata/system/configs/retroarch/config/PCSX-ReARMed/`

### 8. Edit the Configuration File
- Inside the folder, you will find a file named:
  - `/userdata/system/configs/retroarch/config/PCSX-ReARMed/capcom.cfg`
- Open this file and delete its contents, then save the empty file.

### 9. Copy `switchres.ini` from `/etc/`
- From the terminal, type the following command to copy `switchres.ini`:
  ```
  cp /etc/switchres.ini /userdata/system/configs/retroarch/config/PCSX-ReARMed
  ```

### 10. Rename the Copied File
- Rename the copied file to:
  - `capcom.switchres.ini`

### 11. Edit the `capcom.switchres.ini` File
- Open the file and make changes to these lines:
  - Change the `# Apply geometry correction to calculated modelines` section to:
    ```
    h_size                    1.0
    h_shift                   0
    v_shift                   0
    ```

### Explanation of Parameters

- `H-size [0.5 - 1.5]`: Controls the horizontal size of the image (`h_size` option).
- `H-shift [positive or negative, in pixels]`: Controls the horizontal position of the image (`h_shift` option).
- `V-shift [positive or negative, in lines]`: Controls the vertical position of the image (`v_shift` option).

**Important Note:** V-size adjustments cannot be made from software.

### Example Adjustments for a 15kHz Consumer CRT

For a standard 15kHz CRT, here are the typical limitations for geometry adjustments:

- `H-Size Positive: (1.0) 1.1 -> 1.12`
- `H-Size Negative: (1.0) 0.99 -> 0.94`
- `H-Shift Right:   (0) 1 -> 25`
- `H-Shift Left:    (0) -1 -> -25`
- `V-Shift Up:      (0) -1 -> -9`
- `V-Shift Down:    (0) 1 -> 9`

**Note:** Values outside of these ranges may not work as expected.

---

### Result
Once you've completed the steps, the geometry adjustments will be applied to all games in the `capcom` folder.

