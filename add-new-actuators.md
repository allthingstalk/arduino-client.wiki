# add new actuators
So, how do you extend your sketch so that it can use extra actuators?  Let's do the exercise and add an actuator that sends/receives integer values.

## define the actuator id
First thing to do is add an id for your actuator.  The template sketch already has 2 assets predefined, so your new actuator will have the id '3'. To do this, put the following line somewhere at the top of your sketch:
```C
String ActIntId = "3";
```
Note: if you are using the minimal version of the library, you will first have to manually create the actuator on the platform.  

## set up the pin
It's an actuator, so we will also have to set up the pin correctly. You can do this like so:

```C
int ActIntPin = 1;
void setup()
{
  pinMode(ActIntPin, OUTPUT);
  ...
}
```

## add the actuator to the IOT platform
If you are using
## extend the callback function