# switchres.ini Override

## Forcing Super Resolution for Specific Games in RetroArch

1. Create a new under-folder in `/userdata/roms/psx/`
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

