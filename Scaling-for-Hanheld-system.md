# Example GameBoy Advance using a shader

1. Start a game from Emulation Station
1. Go in to the Quick Menu with [HOTKEY] + South button or shift+F1
1. Now back to the Main Menu
1. _Settings->Video->Scaling->Aspect Ratio_
1. Set it from Core **provided** to **Full** 
1. Now back again to the Quick Menu 
1. _Override->Save Content Directory Override_
1. Exit out from the emulator and go in to the newly created folder named in this example to `VBA-M` in the folder

`/userdata/system/configs/retroarch/config`

9. Edit the file `gba.cfg` and delete everything except these two lines

* `aspect_ratio_index = "24"`
* `auto_shaders_enable = "true"`

10. Now lets make a switchres.ini override file

* From the terminal type

`cp /etc/switchres.ini /userdata/system/configs/retroarch/config/VBA-M/gba.switchres.ini`

11. Edit the file `gba.switchres.ini`

Find the line 

* `	user_mode                 auto`

Change it to 

* `	user_mode                 320x240`

* You can also use super resolutions if you want a little bit crispier image.
* 320*8 = 2560
* `	user_mode                 2560x240`

Also change this

* `	dotclock_min              0`

to this

* ` 	dotclock_min              25.0`

12. Save the file. 
13. Start the GBA game again from Emulation Station
14. Go in to the Quick Menu with [HOTKEY] + South button or shift+F1
15. Quick Menu->Shaders->Load Preset
* Navigate to the Pixel-art-scaling folder
* Then choose the `shader pixel_aa_xform.slangp`

16. Go into Shader Parameters
Change the following settings in this order
* Force integer scaling horizontally = (1.00)
* Force integer scaling vertically = (1.00)

17. Go out of the Shader Parameters and save the shader setting.
* Shaders->Save Preset->Save Content Directory Preset
* file named `gba.slangp` will now be saved to the directory 
* `/userdata/system/configs/retroarch/config/VBA-M`

* Next time you load up any GameBoy Advance Game the settings will be applied to all games. 

***

# Example Game Gear using a shader

Game Gear is a special case since it needs to be stretched to 4:3

The original hardware internally outputs  160x144 pixel then horizontally stretched to 4:3 on the hardware while the internal aspect ratio is 10:9. 

1. Start a game from Emulation Station
1. Go in to the Quick Menu with [HOTKEY] + South button or shift+F1
1. Now back to the Main Menu
1. _Settings->Video->Scaling->Aspect Ratio_
1. Set it from Core **provided** to **Full** 
1. Now back again to the Quick Menu 
1. _Override->Save Content Directory Override_
1. Exit out from the emulator and go in to the newly created folder named in this example to `Genesis Plus GX` in the folder

`/userdata/system/configs/retroarch/config`

9. Edit the file `gamegear.cfg` and delete everything except these two lines

* `aspect_ratio_index = "24"`
* `auto_shaders_enable = "true"`

10. Now lets make a switchres.ini override file

* From the terminal type

`cp /etc/switchres.ini /userdata/system/configs/retroarch/config/Genesis Plus GX/gamegear.switchres.ini`

11. Edit the file `gamegear.switchres.ini`

Find the line 

* `	user_mode                 auto`

Change it to 

* `	user_mode                 320x240`

* You can also use super resolutions if you want a little bit crispier image.
* 320*8 = 2560
* `	user_mode                 2560x240`

Also change this

* `	dotclock_min              0`

to this

* ` 	dotclock_min              25.0`

12. Save the file. 
13. Start the GBA game again from Emulation Station
14. Go in to the Quick Menu with [HOTKEY] + South button or shift+F1
15. Quick Menu->Shaders->Load Preset
* Navigate to the Pixel-art-scaling folder
* Then choose the `shader pixel_aa_xform.slangp`

16. Go into Shader Parameters
Change the following settings in this order
* Force aspect ratio = (0.00)
* Horizontal aspect ratio = (4.00)
* Vertical aspect ratio = (3.00)
* Force integer scaling vertically = (1.00)

17. Go out of the Shader Parameters and save the shader setting.
* Shaders->Save Preset->Save Content Directory Preset
* file named `gamegear.slangp` will now be saved to the directory 
* `/userdata/system/configs/retroarch/config/Genesis Plus GX`

* Next time you load up any Game Gear Game the settings will be applied to all games. 

***

* **In v39 the shader `shader pixel_aa_xform.slangp` is not here by default since it was created before v39 was released.**
* **It was requested and created by fishku for just this particular use-case.** 
* **To add it into batocera do the following.**

1. Download the latest nightly release of Retroarch from the [libretro build-bot ](https://buildbot.libretro.com/nightly/linux/x86_64/)
2. Find the latest version of RetroArch.7z and download it
3. Extract the contend of the folder 
* `RetroArch.7z\RetroArch-Linux-x86_64\RetroArch-Linux-x86_64.AppImage.home\.config\retroarch\shaders\shaders_slang`
4. Connect to you Batocera installation and navigate to the folder 
* `/usr/share/batocera/shaders`
5. Copy the files from the folder you just extracted and overwrite the files
6. Don't forget to save the overlay from the terminal 
* batocera-save-overlay


***

# Example GameBoy Advance - Without using a shader (not recommended) 

1. Start a game from Emulation Station
1. Go in to the Quick Menu with [HOTKEY] + South button or shift+F1
1. Now back to the Main Menu
1. _Settings->Video->Scaling->Aspect Ratio_
1. Set it from Core **provided** to **custom** 
1. Now back again to the Quick Menu 
1. _Override->Save Content Directory Override_
1. Exit out from the emulator and go in to the newly created folder named in this example to `VBA-M` in the folder

`/userdata/system/configs/retroarch/config`

9. Edit the file `gba.cfg` and delete everything except this line

* `aspect_ratio_index = "23"`
* Then add in these 4 lines
* `menu_linear_filter = "true"`
* `custom_viewport_height = "160"`
* `custom_viewport_width = "240"`
* `video_scale_integer = "true"`

10. Now lets make a switchres.ini override file

* From the terminal type

`cp /etc/switchres.ini /userdata/system/configs/retroarch/config/VBA-M/gba.switchres.ini`

11. Edit the file `gba.switchres.ini`

Find the line 

* `	user_mode                 auto`

Change it to 

* `	user_mode                 320x240`

* You can also use super resolutions if you want a little bit crispier image.
* 320*8 = 2560
* `	user_mode                 2560x240`

Also change this

* `	dotclock_min              0`

to this

* ` 	dotclock_min              25.0`


* Next time you load up any GameBoy Advance Game the settings will be applied to all games. 


