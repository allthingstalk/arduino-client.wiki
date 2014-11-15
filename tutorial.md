# Tutoral
This page contains a tutorial that explains all the steps required to hook up your sketch to the IOT platform. It explains all the functionality available in the libraries together with some sample code.  Each topic also lists the API versions that are able to perform the described functionality.

## Setting up the connection
No matter which version of the API you are using, setting up the connection with the IOT platform always has to be done. It is a little different for each API version, but there is always a common part that is valid for all.
### Common 
```C
#include <Ethernet.h>					//for the pub/sub client
#include <PubSubClient.h>				//sends data to the IOT platform

EthernetClient ethClient;
void callback(char* topic, byte* payload, unsigned int length);
PubSubClient pubSub(mqttServer, 1883, callback, ethClient);
```
These statements should be put somewhere at the top of the sketch outside of any functions (they are includes & global decelerations).

The first 2 statements are includes for libraries that the script relies on. The Ethernet library provides basic tcp/ip communication.  The PubSubClient library is used to provide 2 way pub-sub communication ([mqtt](http://mqtt.org/)). These includes need to be in your main script, otherwise the libraries are not correctly included in your sketch. Also, the pub-sub client has to be partly initiated in the main sketch (it can't be initiated from within the cloud library) - see further.

Next, the global ethernet object for the pub-sub client is declared. This is used by the mqtt library.

Finally, the mqtt callback is declared and the object is instantiated. The object uses the previously created ethernet object for it's communication. The 'mqttServer' parameter specifies the location of the server. this can be a dns name (char*) or an ip address (byte[]). After the 'mqttServer' parameter, the port is specified. Possible values are: 

- 1883: the default port number for mqtt.
- 8883: the ssl enabled port number. ssl is not always supported on the arduino.

The callback is also used by the mqtt object. It's a function definition that has to be implemented further down in the code. This function is called every time that a value comes in from the cloud. See [receiving data](#receive-data) for more info.

### for minimal

```C
#include <iot_att_min.h>
ATTDevice Device("deviceId", "clientId"); 

void setup()
{
  //set up your pins
  Serial.begin(9600);                // init serial link for debugging
  Device.Subscribe(mac, pubSub);     // setup receiving message from the iot platform (activate mqtt)
}
```
The first thing to do is include the IOT library, which is called 'iot_att_min.h'. The next line creates the object that provides the connection to the cloud. Both should be placed somewhere at the top of your sketch, outside of any function (the Device is a global). The clientId & clientKey parameters (both are char*) can be found on the [IOT website](beta.smartliving.io). They are assigned to you when you create your account.

[insert picture of website]

In the setup part of your sketch, after specifying the pinmode for your pins and optionally initializing the serial link, the connection with the IOT platform is prepared: the Ethernet library and the pub-sub client are started by calling 'Device.Subscribe'.  The 'mac' parameter specifies the mac address of the arduino and the 'pubsub' parameter is the previously declared mqtt object. After calling this function, you are ready to send and receive values. You can't create any devices or assets with the minimal version of the library. These have to be created manually on the website.

### for regular

```C
#include <iot_att.h>
ATTDevice Device("deviceId", "clientId", "clientKey");

void setup()
{
  //set up your pins
  Serial.begin(9600);                   // init serial link for debugging
  
  if(Device.Connect(mac, httpServer))	// connect the device with the IOT platform.
  {
    //create assets here
    Device.Subscribe(pubSub);	       // receive message from the iot platform (activate mqtt)
  }
  else 
    while(true);                                                               
}
```
As in the previous example, we first need to include the IOT library, this time called 'iot_att.h'. The next line creates the object that provides the connection to the cloud. It should also be placed somewhere at the top of your sketch, outside of any function (it's a global). The deviceId, clientId & clientKey parameters (all are char*) can be found on the [IOT website](beta.smartliving.io). ClientId & clientKey are assigned to you when you create your account. The deviceId represents your arduino in the IOT platform and is created when you manually create the device in the IOT website.

[insert picture of device-create-website]

In the 'setup' part of your sketch, you initialize the connection with the IOT platform by calling 'Connect'. This expects the mac address of your ethernet card (byte[]) and the name of the HTTP server that it should use. If calling 'Connect' was successful, you can go ahead and [create your assets dynamically](#creating-assets).  When this is done, the call to 'Device.Subscribe' will start the mqtt communication.  It expects the pubsub object that you previously created.

Note that the setup will not succeed if the call to 'Device.Connect' failed. We don't want the script to do anything if we don't have a connection with the IOT platform. You could change this behavior if you like. Just make certain that you don't try to send any data to the IOT platform if there was no successful connection.

<!--
### for gateway

```C
ATTGateway Gateway(clientId, clientKey); 

void setup()
{
  Serial.begin(9600);                      // init serial link for debugging
  
  // start the Ethernet connection:
  if(Gateway.Connect(mac, httpServer))     // connect the device with the IOT platform.
    Gateway.Subscribe(pubSub);             // set upreceiving message from the iot platform (activate mqtt)
  else 
    while(true);                           //failure, can't continue, so put the app in an ethernal loop so it doesn't do anything else anymore.								
  
  delay(5000);                             //give a little breething space so ethernet is set up properly
  //init xbee
}

```
Setting up the gateway version of the library is pretty similar to setting up the minimal version. That's because with this version, devices & assets are created dynamically in the regular 'loop' function. 

So the first statement declares the global entry point into the library again. It needs the clientId and clientKey.  See the [minimal version](#for-minimal) for more info.

In the 'setup' part of the sketch, you don't usually have to set up any pins cause the arduino now functions as a gateway, pins are used on the other devices.

You still have to call 'Connect' to initialize the Ethernet library and open a connection to the HTTP server. Once this has been done successfully, you still need to start the mqtt client. This is done by calling the function 'Gateway.Subscribe'.

## Creating devices
Available with the API versions:

1. [gateway] (Gateway API)

In the gateway version of the api, it is possible to dynamically create devices from within your script. This effectively turns your arduino into a gateway for other devices. At the moment, only 'xbee' devices are supported. So with the 'gateway' version of the library, you are able to connect multiple xbees to the ATT platform. 

To create a device from within your script, you should use a statement like:

```C
Gateway.AddDevice(devId, "The name of the device", "The description of the device"); 
```   
The function has 3 parameters: the device id, which should be a unique value for all possible xbee devices that connect to the IOT platform. This means that you best use the mac address of the xbee. This value guarantees that the id is unique for all devices. Internally, the library 

-->

## Creating assets
Available with the API versions:
<!--
1. [gateway] (Gateway API)
-->
2. [regular] (Regular API)

With the regular version of the API, it is possible to dynamically create assets for your device. This procedure does use a fair amount of memory on the arduino, so it limits the number of assets that can be used on 1 device. If this is a problem, it's best to either use the minimal version of the library or switch to another arduino board that provides more resources like the arduino yun, mega or tre. Alternatively, you can also use an RPI and switch to the [python library](https://github.com/allthingstalk/raspberrypi-python-client).

```C
char sensorId = '1';			// uniquely identify this asset. Don't use spaces in the id.
char actuatorId = '2';

void setup()
{ 
  if(Device.Connect(mac, httpServer))
  {
    Device.AddAsset(sensorId, F("sensorName"), F("your sensor description"), false, F("int"));   
    Device.AddAsset(actuatorId, F("actuatorName"), F("your actuator description"), true, F("bool"));
    Device.Subscribe(pubSub);
  }
  else 
    while(true);						
}
```
In this example, we first define 2 global chars that represent the id's of the sensors and actuators that we will use to send and receive values to and from the IOT platform. These are chars and not strings or char* in order to save as much memory as possible. You can use most characters available on your keyboard. Exceptions are: space, tab, newline, '/', '+' and "#' which are reserved.  
The minimal version on the other hand has to use the full id of every asset as it doesn't create the assets itself and therefor has no control over how the id's are constructed.  
Make certain that you select id's for your assets (sensors and actuators) that are unique within your script. Usually, you start at '1' and increment for each asset.  
To make the assets available in the IOT platform, you call 'Device.AddAsset'. This will either create the asset or update it. So every time you call this function, any previous asset information in the IOT platform will be overwritten.   
Parameters for AddAsset are: 

1. the local id of the asset. This value should be unique within your script for each asset. The id of the device will be prepended to this value in order to make the id unique in the platform.
2. the name of the asset. This is a char[].
3. a description for the asset.
4. True: the asset is an actuator (it can both send and receive values to/from the IOT platform). False: the asset is a sensor (it can only send values to the IOT platform).
5. the type of the value that the asset produces/accepts. This can be: int, float, bool, string, DateTime (in [ISO 8601 format](http://en.wikipedia.org/wiki/ISO_8601)), TimeSpan (for allowed formats, see [here](http://msdn.microsoft.com/en-us/library/se73z7b9%28v=vs.110%29.aspx))

Be careful: if you manually change the name, description or type information on the website, calling this function will overwrite these manual changes. So it's best to update this information from within your script if you decide to dynamically manage the assets.

Note: once 'Subscribe' has been called, it's no longer possible to create any more assets.

## Using assets
### Send data
Available with the API versions:

1. [Minimal] (Minimal API)
2. [regular] (Regular API)

```C
unsigned int prevVal = 0;                                   //so we only send the value if it was different from prev value.	
unsigned long time;							        //only send every x amount of time.
void loop()
{
  unsigned long curTime = millis();
  if (curTime > (time + 1000)) 		// publish light reading every 1 second to sensor 1
  {
    unsigned int lightRead = analogRead(ValueIn);
    if(prevVal != lightRead){
      Device.Send(String(lightRead), sensorId);
      prevVal = lightRead;
    }
    time = curTime;
  }
  Device.Process();  
}
```
This is a very basic code example for the main body of a sketch. It will periodically (every 1000 milliseconds) read an analog value from pin 0 and send it to the IOT platform if the value is different from the previous one.  The main loop waits for 1 second before checking for a new value and only sends it when there is a difference so that we don't flood the system with too many values. 

'Device.Send' is the function responsible for sending the value to the IOT platform. It takes 2 parameters: the value that needs to be sent, as a string and the Id of the asset for which we are sending a value.  This can be a sensor or an actuator. Why send the value as a string? Well, there are 2 reasons, first off, the platform always expects a string, no matter what the actual data type is and this way, the library only needs 1 function for sending all possible value types without having to do any extra conversions internally, thus saving a little memory.

<!--
3. [gateway] (Gateway API)
-->

### receive data
Available with the API versions:

1. [Minimal] (Minimal API)
2. [regular] (Regular API)

```C
void loop()
{
  //sensor processing
  Device.Process();       //handle incoming data
}

// Callback function: handles messages that were sent from the iot platform to this device.
void callback(char* topic, byte* payload, unsigned int length) 
{ 
  String msgString; 
  {	                                                    
  //put this in a sub block, so any unused memory can be freed as soon as possible, required to save mem while sending data
	char message_buff[length + 1];                  //copy over the payload so that we can add a /0 terminator, this can then be wrapped inside a string for easy manipulation.
	strncpy(message_buff, (char*)payload, length);   //copy over the data
	message_buff[i] = '\0';	                        //make certain that it ends with a null			
		  
	msgString = String(message_buff);
	msgString.toLowerCase();                        //make certain that our comparison later on works ok (it could be that a 'True' or 'False' was sent)
  }
  char* idOut = NULL;
  {
     //put this in a sub block, so any unused memory can be freed as soon as possible, required to save mem while sending data
	int topicLength = strlen(topic);
	
	if (topic[topicLength - 9] == actuatorId)     //warning: the topic will always be lowercase. 
	{
	  if (msgString == "false") {
		digitalWrite(ledPin, LOW);        //change the led	
		idOut = &actuatorId;		                        
	  }
	  else if (msgString == "true") {
		digitalWrite(ledPin, HIGH);
		idOut = &actuatorId;
	  }
	}
  }
  if(idOut != NULL)                        //update the value on the IOT platform: provide feedback on the operation.
    Device.Send(msgString, *idOut);    
}
```
Ok, this is already a bit more interesting. A lot is happening here, not the least of which some optimizations to keep memory usage under control.

To start with, we go back to the 'loop' function.  In order to receive values from the IOT platform to our device, we need to call 'Device.Process()'. This will check the mqtt connection, retrieve any values that are waiting and call the callback function that we specified at the beginning of our script while [setting up the connection](#common). So, if you don't want to receive any values from the IOT platform (not using any actuators), then you don't need to include this function.

Next is the actual callback function. This might look a bit daunting at first, but most of it is really boiler plate code that will never change. In order to explain things though, lets break it down into smaller parts:

#### convert the payload

```C
  String msgString; 
  {	                                                    
  //put this in a sub block, so any unused memory can be freed as soon as possible, required to save mem while sending data
	char message_buff[length + 1];                  //copy over the payload so that we can add a /0 terminator, this can then be wrapped inside a string for easy manipulation.
	strncpy(message_buff, (char*)payload, length);   //copy over the data
	message_buff[i] = '\0';	                        //make certain that it ends with a null			
		  
	msgString = String(message_buff);
	msgString.toLowerCase();                        //make certain that our comparison later on works ok (it could be that a 'True' or 'False' was sent)
  }  
```

First the payload variable is converted into something that's easier to work with: a string. That's because the payload comes in as a raw byte array, but in reality, it's just a string value that has no terminating /0 character. So this is the first boilerplate code that will never change. As a small memory optimization, the whole section is put into its own code block so that the compiler can free the memory used for the temporary message_buff variable when it's no longer used.  
As a final note about this code section: notice the call to 'toLowerCase' near the end. This is to make certain that any boolean values are always converted to lower case. In some situations a boolean value could arrive as 'True' or 'False', but not always. In order to make the comparison for the value easier later on, we convert it to a lower case value. You can remove this line if this is giving you problems for receiving string values where you want to preserve the case formatting. 

#### processing the value

##### for normal

```C
  char* idOut = NULL;
  {
     //put this in a sub block, so any unused memory can be freed as soon as possible, required to save mem while sending data
	int topicLength = strlen(topic);
	
	if (topic[topicLength - 9] == actuatorId)     //warning: the topic will always be lowercase. 
	{
	  if (msgString == "false") {
		digitalWrite(ledPin, LOW);        //change the led	
		idOut = &actuatorId;		                        
	  }
	  else if (msgString == "true") {
		digitalWrite(ledPin, HIGH);
		idOut = &actuatorId;
	  }
	}
  } 
```
The next code block will do the actual processing of the value and send it to the actuator. This is the part of the code that you will most likely have to change the most.   
So what's happening here? Well the idea is simple: you need to check the topic to find out which actuator is receiving a value.  The topic string will always end with the keyword '\command'. Just before that, comes the id of the actuator, so we use 'topic[topicLength - 9]' to check the last character of the actuator id that is being controlled.   
Once we have found the corresponding actuator, we need to send the value. Because the incoming value is a string, we need to convert it to the data type that the actuator expects. In the example above, we are working with a boolean, so there's an extra if statement to see if the incoming value is 'true' or 'false' and call 'digitalWrite' with the appropriate value.  
The 'idOut' field that is used in this code snippet is for [providing feedback](#feedback) to the cloud. See next for more info.

##### for minimal

```C
    if (topic[topicLength - 9] == actuatorId[strlen(actuatorId) - 1])    
    {
      if (msgString == "false") {
        digitalWrite(ledPin, LOW);					        //change the led	
        idOut = actuatorId;		                        
      }
      else if (msgString == "true") {
        digitalWrite(ledPin, HIGH);
        idOut = actuatorId;
      }
    }
  }
```
Because the minimal version works with full id strings instead of single characters, there is a small difference in the code. The example above illustrates this.  Even though the actuator id is a char*, we still only compare the last character as this is usually unique within a device and it saves a bit of processing power (we don't need to compare a full string).  To make this work, we get the last character of the actuator id and compare that to the last character of actuator in the topic that we received. If you like, you can change this behavior and compare the full strings.  
We also don't pass along a pointer to the actuator id cause it's already a pointer, so we can simply assign that to idOut which will be used in the next step.

#### feedback
```C
  if(idOut != NULL)
    Device.Send(msgString, *idOut);  
```  
There is 1 more thing going on in the callback function: we want to let the IOT platform know that the value was correctly processed by calling 'Device.Send' like in the previous code snippet. Instead of calling the 'Send' function after each 'digitalWrite', we store the id of the actuator that we just processed and call this function 1 time at the end of the callback, using the id that we stored and the value that we received.  
This is actually a small memory optimization.  As you can see, the section where the value was processed is also declared in it's own code block so that any local variables can be cleaned up as soon as possible. This saves just a few bytes.