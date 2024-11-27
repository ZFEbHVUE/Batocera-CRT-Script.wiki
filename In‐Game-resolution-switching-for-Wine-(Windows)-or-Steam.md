Using padtokey profile

This example is for steam and the game **Teenage Mutant Ninja Turtles Shredder's Revenge**

* Hold down button A (South)
* Under OPTIONS
* CREATE PADTOKEY PROFILE
* Navigate all the way down to COMBINATIONS
* Select Hotkey+South
* Set it to any key you like
* Save the profile 

Edit the padtokey file
````
/userdata/roms/steam/Teenage Mutant Ninja Turtles Shredder's Revenge.steam.keys
````
Replace 
````
        {
            "trigger": [
                "b",
                "hotkey"
            ],
            "type": "key",
            "target": "KEY_A"
        }
````

With this and change the Hotkey combo to trigger L2
````
        {
            "trigger": [
                "hotkey",
                "l2"
            ],
            "type": "exec",
            "target": "batocera-resolution setMode 480x240.60.00031",
            "description": "Switch Resolution"
        }
````


Start game in 480x270p then switch resolution to 480x240p using Hotkey+L2 (left analog trigger)


***



This is how it should look

````
{
    "actions_player1": [
        {
            "trigger": [
                "hotkey",
                "start"
            ],
            "type": "exec",
            "target": "kill $(pidof steam)",
            "description": "Exit Steam"
        },
        {
            "trigger": [
                "hotkey",
                "l2"
            ],
            "type": "exec",
            "target": "batocera-resolution setMode 480x240.60.00031",
            "description": "Switch Resolution"
        }
    ]
}
````

## Resolution Note


batocera-resolution setMode 480x240.60.00031

Might be different for your monitor profile. 

Open the file 

````/userdata/system/videomodes.conf````

For arcade_15 its 
`480x240.60.00031:480x240 1.0:0:0 15KHz 60Hz`

=
 
`480x240.60.00031`

= `batocera-resolution setMode 480x240.60.00031`

For ntsc its 
`480x240.60.00026:480x240 1.0:0:0 15KHz 59.94Hz`

=
 
`480x240.60.00026`

= `batocera-resolution setMode 480x240.60.00026`


