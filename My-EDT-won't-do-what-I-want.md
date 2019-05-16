Sometimes EDTs freeze up. They do nothing. Nothing apart from frustrate.

Annoyingly the symptoms aren't very clear. An EDTs just an EDT, right? There's not much you an glean about its mental health from the outside. Equally the phone app doesn't present as particularly sickly either; it will seemingly work fine, respond to your instructions (might be a bit slower than normal) but just won't finish executing the command you want it to despite heading off to do so like obedient puppy. 

Some personal favourites; 
- phone apps that won't find a device when scanning, despite the batteries of both EDT & phone being fully charged, the devices being side by side & finding seemingly every other Bluetooth device on the planet
- phone apps that will find the device but can't connect with it
- phone apps that won't process raw data files

Common to all of the above is that closing the EDT app or Force Stopping it has no effect.   

The first 2 issues above are connected with the Bluetooth connection issues, probably brought on by a connection being broken by the Android device going out of range or the app closing / crashing without using the disconnect function. The latter is a big problem as the app is not stable on the low spec phones that I tend to use. The third issue above is a little odd; I've certainly experienced it but it shouldn't be a Bluetooth thing, as it is constrained to process on the phone. All comms with the EDT have been completed successfully, the phone app is just converting HEX encoding to text encoding (or something).

# Fixing a frozen EDT
Once you've decided you have a frozen EDT fixing it is thankfully straight forward. 

Close & Force Stop all apps you can, for sure the EDT app & File Manager. on your Android applications folder got to;

Settings >> Apps >> EDT app (or File Manager) >> Force Stop

Gently unscrew the 2 halves of the EDT. Remove the internal gubbins from the casing & pop the 2 AA batteries out of their clips.

$$$ image

Don't misplace the silica gel pouch. 

If you have a digital voltmeter test the battery voltages. They are rated at 3.6v. If they are <3.0v make a note & get some new ones from Alphasense. The EDT isn't very tolerant of low voltages but it should hold up for a while. A healthy EDT will also drain both batteries at the same rate. If it hasn't make a note & keep an eye on the EDT's battery performance.

Now the EDT has been powdered down for a while, put everything back together (including the silica gel pouch in the recess). Insert the gubbins in the case, align the key notch in the key slot & screw shut. Do not over tighten.

$$$ image

# Check the EDT
The procedure above should have rest the EDT. Using the EDT app, progress the workflow with which you encountered the problem to test the that the reset has worked.

# Resetting the EDT datetime
The procedure above will have cleared the EDT's on board real time clock. You must now reset it using the mobile app to ensure you log measurements against the correct time.

From the app home screen, got to the stacked dot menu & select $$$

