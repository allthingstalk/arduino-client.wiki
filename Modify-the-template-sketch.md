# Modify the template sketch

## download the template
The first thing to do is get all the code from the github library. You can download it from [here](https://github.com/allthingstalk/gif_arduino/archive/master.zip). Expand the zip and copy the contents of the 'library' directory into your arduino library directory (this is usually {my documents}/Arduino/libraries).  
For this how-to, we are going to use the template sketch found in the 'iotDemo', so make a copy of this directory and rename it to your new project. Don't forget the give the sketch inside the directory the same name (required for the Arduino build environment). Now lets open the sketch: double click on it, which should open your arduino development environment.

## Specify your credentials
The first thing to do is fill in your client id & key.  Find the following lines in the sketch:

```C
char clientId[] = ""; // Your client id comes here";
char clientKey[] = "";// Your client key comes here";
```
Fill the empty strings with the values that you found on the 'makers' version of the IOT website. These values can be found in your account details. Alternatively, these values are also depicted in the details page of every device.  

[insert picture here]

## Your device id
The next thing you need is a device id. The sketch won't automatically create a device in the platform, you'll need to do this manually. To do this, you need to go to the devices tab and press on the button labeled 'Create'. Provide a name and optional description for the device and again press 'Create'.   This will bring you on the details page of the newly created device.   
The device Id can be found in the upper right corner of the details page underneath the label 'Device Id'. Select this value, copy it and paste it in your sketch between the string quotes in the line depicted below. 
```C
char deviceId[] = "";// Your client key comes here";
```

## the MAC address
Next up is the mac address of your arduino. This is important for your local network. The ethernet library is not able to automatically get this value from the ethernet card that the arduino uses. If you want to use multiple arduinos, you best replace this value with the actual mac address of your card. This way, your router can better handle dhcp requests from your boards.  
If you are working with an arduino ethernet, the mac address is usually printed on the back of the board. Just replace the values in the line that looks like this:
```C
byte mac[] = {  0x90, 0xA2, 0xDA, 0x0D, 0xE1, 0x3E };
```
## define your sensor and actuator