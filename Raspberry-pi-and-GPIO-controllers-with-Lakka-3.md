Support for direct GPIO controllers is available in lakka since a while, this is a brief report of my successfully experience on a raspberry pi 4 running Lakka 3.

I modified the mk_arcade_joystick_rpi kernel module to add support for Raspberry Pi 4 as the code for GPIO Pull Ups changed from previous pi versions.


this is the supported wiring, GPIO 2 and 3 added to include a custom Hotkey button

![](https://github.com/DigitalLumberjack/mk_arcade_joystick_rpi/raw/hotkeybtn/wiki/images/mk_joystick_arcade_GPIOsb+-hk.png)

Steps are easy:
1. create the joystick.conf file in the directory /storage/.config/modprobe.d with this content:

`options mk_arcade_joystick_rpi map=1,2`

in case You can customize the pin assignment to reflect your wiring, this is the same as previous but manually:

`options mk_arcade_joystick_rpi map=3,4 gpio=4,17,27,22,10,9,25,24,23,18,15,14,2 gpio2=11,5,6,13,19,26,21,20,16,12,7,8,3`

There are 13 possible gpio with button order: Y-,Y+,X-,X+,start,select,a,b,tr,y,x,tl,hk. Use -1 for unused pins. 

2. create the mk_arcade_joystick_rpi.conf file in the directory /storage/.config/modules-load.d with this content:

`mk_arcade_joystick_rpi` 

that's it, reboot then do binding in the retroarch input interface, You'll need a keyboard or another already configured controller to navigate in the retroarch UI.
 
In case You can test the controller 1 with 

`jstest /dev/input/js0` 

and the controller 2 with

`jstest /dev/input/js1`

don't worry if there is not exact match on function/input, just check all buttons/joystick trigger an input then during bind You'll set the proper function to each button.

  

Have fun!