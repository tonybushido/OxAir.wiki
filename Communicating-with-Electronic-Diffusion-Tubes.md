Some notes on with Alphasense Electronic Diffusion Tubes (ETDs). If you can herd cats you can work with these.

This how-to has been prepared for the LCON air quality working group. To connect to & interact with an Alphasense EDT you need an Android phone with the Alphasense comms app installed. LCON have 8. Follow the work flow below. Be patient, sometimes the Bluetooth connections between phone & EDT can be annoying.

## Launch the Alphasense app
Locate & launch the Alphasense app your Android phone by tapping.

![](https://github.com/tonybushido/OxAir/blob/master/images/img001a.jpg)

## Alphasense EDT Home Screen
There are 2 menus on the app, 1 to the left & 1 to the right of the app title bar.

![](https://github.com/tonybushido/OxAir/blob/master/images/img002.jpg)

## Scan for available EDT devices
Tap the left hand menu (3 stacked lines) to access the menu shown below. Choose 'scan' from the menu to find devices in range. You can perform the same commands using the right hand menu (3 stacked dots), not shown.

![](https://github.com/tonybushido/OxAir/blob/master/images/img003.jpg)

## Find your EDT
Locate & select your EDT in the list displayed on the app. You should be able to find the unique 8 digit identifier code for your EDT, you'll find this on the side of your EDT & hopefully in the list. There may be lots of other Bluetooth devices. Tapping the code will select it.

![](https://github.com/tonybushido/OxAir/blob/master/images/img004.jpg)

## Connect to your selected EDT
From the stacked dots menu, select the 'connect' option.

![](https://github.com/tonybushido/OxAir/blob/master/images/img005.jpg)

## Connection complete
If all his good the app screen status will update to 'connected', the timeseries graph will begin updating & some other parameters will change.

![](https://github.com/tonybushido/OxAir/blob/master/images/img006.jpg)

## Connection not so complete
Sometimes the connection does not complete. Nothing obvious goes wrong, no errors but equally nothing updates. This often happens when an EDT has not been 'disconnected' properly. As a work around you need to kill the Alphasense app & start again. This seems to free up the hung Bluetooth connection.

![](https://github.com/tonybushido/OxAir/blob/master/images/img006a.jpg)

## Killing the Alphasense Android app
Find & launch the Settings menu on your phone.

![](https://github.com/tonybushido/OxAir/blob/master/images/img007.jpg)

Follow these menu options:  

Settings >> Apps & Notifications >> Apps >> Alphasense EDT >> Force Stop

![](https://github.com/tonybushido/OxAir/blob/master/images/img007a.jpg)

Now restart from the top of this work flow. https://github.com/tonybushido/OxAir/wiki/Communicating-with-Electronic-Diffusion-Tubes#launch-the-alphasense-app
