Sometimes EDTs freeze up. They just will not do what you want.  You'll find yourself questioning you own abilities. You'll think you've turned into your mum. 

# Symptoms
Annoyingly the symptoms aren't very clear. An EDTs doesn't present much to the eye regards their internal mental health. At the same time the mobile app won't appear particularly sickly either; it will seemingly work fine, respond to your instructions, perhaps appear a little sluggish but that's a tough one to call. The app just won't finish executing the command you want, despite heading off in the right direction, like obedient puppy. 

Some personal favourites examples in this vein; 
- phone apps that won't find a device when scanning, despite the batteries of both EDT & phone being fully charged, the devices being side by side & finding seemingly every other Bluetooth device on the planet
- phone apps that will find the device but won't connect 
- phone apps that won't process raw data files
- phone apps that won't show most recently downloaded or processed data files

Common to all of the above is that closing the EDT app & Force Stopping it has no effect.   

Then the penny will drop. Bluetooth has frozen on your EDT.

# Causes
The first 2 issues (above) are connected with the Bluetooth connection issues, probably brought on by a connection being broken by the Android device going out of range or the app closing / crashing without using the disconnect function. The latter is a big problem as the app is not stable on the low spec phones that I tend to use. The third & fourth are perhaps more Android related but I've certainly experienced them & the fixes below have helped. 

# Fixing a frozen EDT
Once that penny has dropped & you've decided you have a frozen EDT fixing it is straight forward. 

1. Close all apps on the on the phone in the correct way

2. Force Stop the EDT app & File Manager; from your Android applications folder got to;

   Settings >> Apps >> EDT app (or File Manager) >> Force Stop

3. Gently unscrew the 2 halves of the EDT & remove the internal sensor chassis from the casing 

4. Pop the 2 AA batteries out of their clips

$$$ image

5. Keep the silica gel pouch safe somewhere 

6. If you have a digital voltmeter test the battery voltages. They are rated at 3.6v. If they are <3.0v make a note & get some new ones from Alphasense for later. The EDT isn't very tolerant of low voltages but it should hold up for a while at 3.0v persistent problem will indicate its time to change. A healthy EDT will also drain both batteries at the same rate. If it hasn't make a note & keep an eye on the EDT's battery performance, again persistent freezes will probably mean a call to Alphasense.

7. Now the EDT has been powdered down for a while, put everything back together (including the silica gel pouch in the recess at one end of the chassis). Insert the chassis into the case. Align the key on the internal chassis with the key slot in the casing - it prevents installing the senor in the case upside-down. The screw shut. Do not over tighten.

$$$ image

# Check the EDT
The procedure above should have reset the EDT. To check from the EDT app, progress the workflow that you encountered the problem with originally. If not, go through the process again, perhaps  leaving the batteries out longer. Double-double check the manual to make sure everything else is good. Ask someone else to do it (normally does the trick). If all else fails ring Alphasense.

# Resetting the EDT datetime
The procedure above will have cleared the EDT's real time clock. You must now reset it using the mobile app to ensure you log measurements against the correct time.

## Scan for your device 
From the home screen on the EDT app, use either the left or right hand side menus on the app title bar.

![](https://github.com/tonybushido/OxAir/blob/master/images/img002.jpg)
![](https://github.com/tonybushido/OxAir/blob/master/images/img003.jpg) 

## Select & connect

![](https://github.com/tonybushido/OxAir/blob/master/images/img004.jpg) 
![](https://github.com/tonybushido/OxAir/blob/master/images/img005.jpg)

## Reset time & date
When connected, from the stacked dots menu choose Set Time/Date

![](https://github.com/tonybushido/OxAir/blob/master/images/img008.jpg)

## Job done

Hope this works for you, drop me a line if you have problems.




