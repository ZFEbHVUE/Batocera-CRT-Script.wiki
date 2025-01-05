### How to add and test resolutions
  
Let's start with adding the resolution **384x224@60hz**

From terminal type

`switchres 384 224 60 -i switchres.ini -c`

Or using the force `-f` command like this

`switchres 384 224 60 -f 384x224@60 -i switchres.ini -c`

It should output two lines similar to this: 

`Switchres: Calculating best video mode for 384x224@60.000000 orientation: normal`
`Switchres: Modeline "384x224_50 15.600000KHz 50.000000Hz" 7.378800 384 395 430 473 224 259 261 312   -hsync -vsync`

Now we know that it works for you monitor profile. 

Now let's add it to the available videomodes

Edit both files : `/userdata/system/videomodes.conf` & `/userdata/system/videomodes.conf.bak`

Now lets lets look at how the resolutions are added.

We are going to use the monitor profile `arcade_15` as a reference for this. 

Now lets break it up. 

Lets look at the first line.

`240x240.60.00001:240x240 1.0:0:0 15KHz 60Hz`

The first section is the resolution `240x240.60` 

The second is the number `00001` in the list

The third after `:` is the text displayed in Emulation Station and also the geometry adjustments read by switchres
`240x240 1.0:0:0 15KHz 60Hz`

Ok so lets now add the resolution to the conf files. 

`384x216.60.00054:384x216 1.0:0:0 15KHz 60Hz`

it should be placed at the bottom of the files and the number needs to be `54` since the resolution above ends with `53`

That's it. Just save the files and the resolution is added. 