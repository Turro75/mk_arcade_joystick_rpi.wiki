Support for direct GPIO controllers is available in lakka since a while, this is a brief report of my successfully experience on a raspberry pi 3b+ running Lakka 2.3.2.

After several failing test on trying to compile and run GPIOnext and retrogame.c, I realized that Lakka supports the raspberry game-hat which uses GPIO as driver for controllers.
Reading a little bit the related docs I found that it could work and it is!

This is valid only for this 2 players wiring:



![](https://github.com/recalbox/mk_arcade_joystick_rpi/raw/master/wiki/images/mk_joystick_arcade_GPIOsb+.png)

Steps are easy:
1. create the joystick.conf file in the directory /storage/.config/modprobe.d with this content:

`options mk_arcade_joystick_rpi map=5,2 gpio=17,4,27,22,10,9,25,24,23,15,18,14`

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

