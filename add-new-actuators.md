# add new actuators
So, how do you extend your sketch so that it can use extra actuators?  Let's do the exercise and add an actuator that receives (and sends) integer values.  
For this tutorial, we are starting from the template sketch found in 'examples/iot-demo'.
<!--
## define the actuator id
First thing to do is add an id for your actuator.  The template sketch already has 2 assets predefined, so your new actuator will have the id '3'. To do this, put the following line somewhere at the top of your sketch:
```C
char ActIntId = '3';
```
By convention, a number is used, but as the value is a character, it's allowed to use most values on the keyboard. Don't use space, tab, newline, '\', '+' or '#' though, these are reserved characters.  
Note: if you are using the minimal version of the library, you will first have to manually create the actuator on the platform and then copy-paste the full id into your sketch. You can create the actuator on the device details page.  
The 'normal template' uses a single character to identify the actuator in order to save on memory cause many arduinos have a very limited memory space while strings and string manipulations tend to use up a significant amount of memory.
-->
## set up the pin
You need to specify the pin number for every asset (both sensors and actuators). This value is not only used for setting up the the arduino, it's also used to identify the asset in the cloud app (actually, the library will add the pin number at the end of the device-id to make a unique id for every asset in the system). To define your actuator, you can do:

```C
int ActIntPin = 1;
void setup()
{
  pinMode(ActIntPin, OUTPUT);
  ...
}
```

## add the actuator to the IOT platform
We also have to dynamically create the new actuator. Adding the new actuator to the IOT platform is very easy, just add the following line to your setup code (after calling 'Device.Connect'):

```C
Device.AddAsset(ActIntPin, F("actuator_name"), F("your actuator description"), true, F("int"));
```
The parameters to the call are this:

1. the pin number of the actuator as we have declared [above](#set-up-the-pin).
2. the name of the actuator. This can be any free form text.
3. a description for the actuator. This can again be any free form text.
4. the boolean value 'true', to indicate that the asset is an actuator.
5. the data type that the actuator expects/produces.  As we are creating an analog actuator, we use the value 'int'. We could also have used a 'double'.

## extend the callback function
We also need to extend the callback function so that we can control the actuator from within the IOT platform, for instance through a rule.  This will be the most work.  
Here's the new bit of code that should be added/replaced in the callback function of the normal template:
```C
if (topic[topicLength - 9] == (actuatorId + 48))   
{
  ...
}
else if (topic[topicLength - 9] == (ActIntPin + 48)){
  analogWrite(ActIntPin, msgString.toInt());
  idOut = &ActIntPin;
}
```
The part that handles the original actuator has been removed to keep it short. The important bit is at the end: the topic is checked to see if it ends with the newly created actuator pin (we add 48 to the pin number, cause the topic in the callback function is a string, so we need to convert the pin number to an ascii character), if so, call 'analogWrite' and pass it the pin nr of the actuator and the new value that the IOT platform has sent to the device. As analogWrite expects an integer value, we must first convert the new value to an int.   
Finally, the pin number of the new actuator is stored in 'idOut' so we can give some feedback to the IOT platform: let it know the new value of the actuator. The last step is strictly speaking not necessary, but it provides useful information back to the IOT platform: it allows you to check the current value of the actuator without actually having to be physically near the arduino.

## Done
And that's it: compile and upload your sketch and your are ready to experiment.  Have fun...