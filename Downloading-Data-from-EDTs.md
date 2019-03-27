This how-to has been prepared for OxAir & the LCON air quality working group to download data from an Alphasense EDT.  You need an Android phone with the Alphasense comms app installed. Connect the phone to the EDT & follow the work flow below. As always be patient, sometimes the Bluetooth connections between phone & EDT can be annoying.

## Downloading Data from the EDT
With the phone app & EDT connected, see $$$, from the stacked dots menu select 'download'.

![](https://github.com/tonybushido/OxAir/blob/master/images/img008.jpg)

The app should initiate download. A cryptic notification icon may appear in the notification bar / tray at the top of the phone screen. To check drag the notifications bar down.

![](https://github.com/tonybushido/OxAir/blob/master/images/img008a.jpg)

## Check Download status
The status of the download should be shown as a progress bar or incrementing grid array. When it completes (could be a while) it will tell you.

![](https://github.com/tonybushido/OxAir/blob/master/images/img009.jpg)

## Processing Downloaded Data
By default EDT observation data is downloaded in CSV format but the numbers are in hexadecimal. To convert to Base10 decimal format the raw data downloads must be processed. With the app open, from the stacked line menu select 'process'.

![](https://github.com/tonybushido/OxAir/blob/master/images/img010.jpg)

## Navigate to the Downloaded Raw Data File
There are several ways of locating a raw data file. Navigating to 'Recent' files in the 'Process' menu may be one option.

![](https://github.com/tonybushido/OxAir/blob/master/images/img011.jpg)

If this is too full of recent junk, drill down on the 'Internal storage' option to navigate to `/Internal storage/EDT_data/raw` & select the file to process. File names conveniently include a timestamp of the download date.

![](https://github.com/tonybushido/OxAir/blob/master/images/img012.jpg)

The app will then process the selected file.

![](https://github.com/tonybushido/OxAir/blob/master/images/img013.jpg)

When complete, which may take a while for larger files, the output is saved to `/Internal storage/EDT_data/processed` folder.

![](https://github.com/tonybushido/OxAir/blob/master/images/img014.jpg)
