The ESTF pdp2011 included changes:

+ Pidp11 Console
+ External 8 digit 7 segment address display
+ 6 (of 8) 7 segment data display
+ External Halt switch
+ External Continue switch
+ External Run (not halt) LED
+ External RS232 interface with optional RTS/CTS handshake
+ External Ethernet using ENC124J600 module
+ Amber VGA screen with PS2 keyboard
+ DIP switch options

|Switch No|Switch off|Switch on|
|---------|-------------|------|
|1|no action|beep boot|
|2|disk interface|DL|other|
|3|DK|DL|
|4|console swap|VGA|Serial 1|

There is a build option to disable the requirement to have a Pidp11 console attached, I'll make this switchable when I figure out how to do it.

The halt switch is wired to XOR the condition of the console halt switch
The cont switch is OR together with the console cont switch.

The console swap feature is there to allow operation with PDP11GUI on the serial port.
If the default autoboot rom without monitor is in use then a ram copy of the m9312 monitor may be used instead.

I'm investigating adding another rom simulation to the system to included some utility functions.
This may have to be enabled with another dip switch option.

![ESFT Board](https://github.com/DavidJRichards/pdp2011/blob/master/pictures/IMG_20190603_180800.png)
