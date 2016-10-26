Welcome to the My-Garage wiki!


This describes the implementation called: PiGMi

**Pi**

**G**arage

**M**onitor via the 

**I**nternet



![Pi Zero](https://github.com/robboz4/My-Garage/blob/master/Misc/Hardware/IMG_2591.jpg)

Pi Zero Version using 1 relay.



![Pi 3 Version](https://github.com/robboz4/My-Garage/blob/master/Misc/Hardware/IMG_2595.jpg )

Pi3 Version using 3 relays.

The following page describes the various screens, installation notes and customizing tips for an implementation of My-Garage. I have used  the PIGMi implementation for screen shots.

## Logging in

![Login screen](https://github.com/robboz4/My-Garage/blob/master/Misc/ScreenShots/Login.png)

After the initial set up of user(s) and password(s) this is the initial screen you will be presented with.

## About

![About.html](https://github.com/robboz4/My-Garage/blob/master/Misc/ScreenShots/%20About.png)

Information about the authors and the program.

## Setting

![settings Screen](https://github.com/robboz4/My-Garage/blob/master/Misc/ScreenShots/Settings.png)


From this screen you can configure the door names. If a door name is left blank it is assumed not to be there. The set up supports a maximum of 3 doors. 

You can configure the relay pins and magnet switch pins for each door. However, they must match the wiring of the Raspberry Pi GPIO pins or you will get inconsistent or erroneous results.

You can configure the open and close time out values. These determine when the system will report a door that has either failed to open or close. From testing it appears 3 seconds is a good value for opening and 15 seconds for closing. These values are based on the simple fact that there is only one magnetic switch to determine if the door is opening or not. The magnet is attached to the door, so in testing 3 seconds was enough to determine the door has moved towards the open position, and 15 seconds for it to close. It does not mean that the door has opened all the way only it has moved enough to open the switch. The closing operation has the same limitations. However, these days doors have extra detection on closing. So if there is an obstruction the door has probably reopened. By refreshing the main screen the actual position will be reflected in the screen. If a door did in fact close when it reported it was obstructed, then perhaps the timeout value needs to be longer, that is it takes longer to close the door than 15 seconds.

You can also configure the monitor program PiGMiMon ([https://github.com/robboz4/PiGMiMon](PiGMiMon Program)). You will need at least an email account on Google that you can send emails from. Then you can set up an email recipient and/or an SMS number to send alerts to if you arm the monitor. The arm/disarm function is also configured from this page. There is an optional set of configurational parameters to be used with PiGMiMon. You will need to see the PiGMinMon ([https://github.com/robboz4/PiGMiMon](PiGMiMon Readme))[PiGMiMon](https://github.com/robboz4/PiGMiMon) page for information on set up and potential changes to configure it for your system.


## Main Screen

![Main screen](https://github.com/robboz4/My-Garage/blob/master/Misc/ScreenShots/MainScreen.png)

After successfully logging in this is the main screen. It reports the current settings of the doors. The doors can be open/closed from this screen. There is a drop down menu for log access, settings, about and a log out option.

## Logging

![Log output example](https://github.com/robboz4/My-Garage/blob/master/Misc/ScreenShots/Logging.png)

This is an example of the data in the logging file.

## Warnings

If a door fails to open in the configured seconds it will report **"Jammed"**. If the door fails to close in the configured seconds it will report **"Obstructed"**

![Warnings](https://github.com/robboz4/My-Garage/blob/master/Misc/ScreenShots/Warnings.png)

## Wiring:


Simplified Wiring Diagram:

![Wiring Image](https://github.com/robboz4/My-Garage/blob/master/Misc/Simple%20wiring%20Diagram.jpeg)

## Installation Notes:

For added security I moved the Apache listening port to a different port number. Check Apache2 documentation and look at ports.conf.

To make sure that My-Garage (PiGMi) can write to the log and configuration files, make the owner and group of the config and logs directory www-data.

I had a different magnetic switch that I installed. This switch was from radio Shack I think. Anyway it operated in the opposite manner to the Adafruit switch. So all doors reported "Open" when they were closed and visa versa. You will need to change the constants in mgserver.php:

     ` // Sensor states`

    `const MagnetsTogether = "0";    // Door and wall magnets aligned  `

    `const MagnetsApart    = "1";    // Door and wall magnets not aligned  `

Or if you are not happy trying to edit code, then carefully rename the images... the open(ing) images to be close(ing) images and close(ing) to open(ing). 

## Customizing:

The images used can be replaced by over writing the files in the images directory with your own. You will have to use the same names or else change the code for your image names. You will need to make your own versions of jammed and obstructed or just use the existing ones. The files used during opening and closing are animated gifs. These can be easily made by taking several shots of the door in various stages and then using the following web page: [gifmaker](http://gifmaker.me)