# Forcing super resolution for specific games in Retroarch

* Create a new under-folder in `/userdata/roms/psx/` 

* Name the folder to `super_res`

Place the games you want to force a super resolution for here
* `/userdata/roms/psx/super_res`

Select Core in Emulation Station for that game to this
* Core: PCSX-ReARMed

* Start the game from Emulation Station

* Quick Menu with [HOTKEY] + South button or shift+F1
* Override->Save Content Directory Override
* Exit out from the emulator and go in to the newly created folder named in this example to PCSX-ReARMed in the folder
* `/userdata/system/configs/retroarch/config/PCSX-ReARMed/`

Here you will now find a file named
* `/userdata/system/configs/retroarch/config/PCSX-ReARMed/super_res.cfg`

Edit and delete the content of that file so it is blank and save it.

Copy switchres.ini from` etc/`

`cp /etc/switchres.ini /userdata/system/configs/retroarch/config/PCSX-ReARMed`

rename it to 
* `super_res.switchres.ini`

edit the file and change 
*     `dotclock_min              0`
to
*     `dotclock_min              25`

* This will trigger the super resolution 2560
