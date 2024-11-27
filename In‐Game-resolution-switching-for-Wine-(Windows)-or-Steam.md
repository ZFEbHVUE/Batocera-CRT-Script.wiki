Using padtokey profile

This example is for steam

Teenage Mutant Ninja Turtles Shredder's Revenge

Start game in 480x270p then switch resolution to 480x240p using Hotkey+L2 (left analog trigger)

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