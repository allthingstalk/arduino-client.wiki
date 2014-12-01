# Modify the template sketch

## download the template
The first thing to do is get all the code from the github library. You can download it from [here](https://github.com/allthingstalk/arduino-client/archive/master.zip). Expand the zip and copy the contents of the 'library' directory into your arduino library directory (this is usually {my documents}/Arduino/libraries).  
For this how-to, we are going to use the template sketch found in the 'examples/iot-demo', so make a copy of this directory and rename it to your new project. Don't forget the give the sketch inside the directory the same name (required for the Arduino build environment). Now lets open the sketch: double click on it, which should open your arduino development environment.

## Specify your credentials
The first thing to do is fill in your client id & key.  Find the following lines in the sketch:

```C
char clientId[] = ""; // Your client id comes here";
char clientKey[] = "";// Your client key comes here";
```
Fill the empty strings with the values that you found on the 'makers' version of the IOT website. These values can be found in your account details. Alternatively, they are also depicted in the details page of every device.  

## Your device id
The next thing you need is a device id. The sketch won't automatically create a device in the platform, you'll need to do this manually. Just go to the devices tab on the makers version of the IOT site and press on the button labeled 'Create'. Provide a name and optional description for the device and again press 'Create'.   This will bring you on the details page of the newly created device.   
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
In the final step of this how-to we will prepare your sensor and actuator. The template sketch uses 1 sensor and 1 actuator. More details on how to change this can be found in the [tutorial](tutorial) and the how-to for [adding new actuators](add-new-actuators).  
The template sketch uses an actuator connected to digital pin 8 and a sensor connected to analog pin 0. If you want to change this, replace the correct pin numbers in the following lines:
```C
int InputPin = 0;                                            // Analog 0 is the input pin, also identifies the sensor in the cloud
int ledPin = 8;                                             // Pin 8 is the LED output pin, also identifies the actuator in the cloud
```
Be aware that if you change the actuator to an analog pin or the sensor to a digital pin that you will also have to change the way that values are read and sent from/to the pins. This happens in the following lines of code:
```C
unsigned int lightRead = analogRead(InputPin);	 // read from light sensor (photocell)
...
digitalWrite(ledPin, LOW);                       //change the led	
```
Finally, in this sketch, the sensor and actuator are created automatically.  You probably want to change the name and description for both. Just replace the strings in the following 2 lines:
```C
Device.AddAsset(InputPin, F("Sensor_name"), F("your sensor description"), false, F("int"));   
Device.AddAsset(ledPin, F("actuator_name"), F("your actuator description"), true, F("bool"));
```
If you decided to change the actuator to an analog pin or the sensor to a digital pin, don't forget to update the data type in the 'AddAsset' function calls.   
If the pin is digital, you should use 'bool'. If it's analog, you can either use 'int' or 'float'. There's also the option of using 'string' in case you used an lcd-display as actuator.

## Done
And that's it! you are ready to compile and run your sketch. Have fun...