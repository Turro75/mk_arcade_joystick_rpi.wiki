Support for direct GPIO controllers is available in lakka since a while, this is a brief report of my successfully experience on a raspberry pi 4 running Lakka 3.

I modified the mk_arcade_joystick_rpi kernel module to add support for Raspberry Pi 4 as the code for GPIO Pull Ups changed from previous pi versions.


This is valid only for this 2 players wiring:



![](https://github.com/recalbox/mk_arcade_joystick_rpi/raw/master/wiki/images/mk_joystick_arcade_GPIOsb+.png)

Steps are easy:
1. create the joystick.conf file in the directory /storage/.config/modprobe.d with this content:

`options mk_arcade_joystick_rpi map=1,2`
`options mk_arcade_joystick_rpi map=4,5 gpio=  gpio2=`

2. create the game-hat.conf file in the directory /storage/.config/modules-load.d with this content:

`mk_arcade_joystick_rpi` 

that's it, reboot then do binding in the retroarch input interface, You'll need a keyboard or another configured controller.
 
In case You can test the controller 1 with 

`jstest /dev/input/js0` 

and the controller 2 with

`jstest /dev/input/js1`

don't worry if there is not exact match on function/input, just check all buttons/joystick trigger an input then during bind You'll set the proper function to each button.

tips:
in some mame/fba games the SELECT button set as hotkeys doesn't allow getting the coin insert for player1, a quick workaround is setting the START button as hotkeys and SELECT as EXIT function.  

Have fun!