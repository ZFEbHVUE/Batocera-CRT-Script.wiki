# Example GameBoy Advance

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

`	user_mode                 auto`

Change it to 

`	user_mode                 320x240`

12. Save the file. 






