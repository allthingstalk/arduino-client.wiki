Welcome to the gif_arduino wiki!

# API
These pages describe the api structure.

1. [Minimal] (Minimal API)
2. [regular] (Regular API)
3. [gateway] (Gateway API)

# Usage
Some short descriptions on the main functionality of the libraries together with some sample code.  Each topic also lists the API versions that are able to perform the described functionality.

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
These statements should be put somewhere at the top of the script outside of any functions (they are includes & global decelerations).

The first 2 statements are includes for libraries that the script relies on. The Ethernet library provides basic tcp/ip communication.  The PubSubClient library is used to provide 2 way pub-sub communication ([mqtt](http://mqtt.org/)). These includes need to be in your main script, otherwise the libraries are not correctly included in your sketch. Also, the pub-sub client has to be partly initiated in the main sketch (it can't be initiated from within the cloud library) - see further.

Next, the global ethernet object for the pub-sub client is declared. This is used by the mqtt library.

Finally, the mqtt callback is declared and the object is instantiated. The object uses the previously created ethernet object for it's communication. The 'mqttServer' parameter specifies the location of the server. this can be a dns name (char*) or an ip address (byte[]). After the 'mqttServer' parameter, the port is specified. Possible values are: 

- 1883: the default port number for mqtt.
- 8883: the ssl enabled port number. ssl is not always supported on the arduino.

The callback is also used by the mqtt object. It's a function definition that has to be implemented further down in the code. This function is called every time that a value comes in from the cloud. See [receiving data](#receive-data) for more info.

### for minimal

```C
ATTDevice Device(deviceId, clientId); 

void setup()
{
  //set up your pins
  Serial.begin(9600);                // init serial link for debugging
  Device.Subscribe(mac, pubSub);     // setup receiving message from the iot platform (activate mqtt)
}
```
The first line creates the object that provides the connection to the cloud. It should also be placed somewhere at the top of your sketch, outside of any function (it's a global). The clientId & clientKey parameters (both are char*) can be found on the [IOT website](beta.smartliving.io). They are assigned to you when you create your account.

[insert picture of website]

In the setup part of your sketch, after specifying the pinmode for your pins and initializing the serial link, the connection with the IOT platform is prepared: the ethernet library and the pub-sub client are started by calling 'Device.Subscribe'.  The 'mac' parameter specifies the mac address of the arduino and the 'pubsub' parameter is the previously declared mqtt object. After calling this function, you are ready to send and receive values. You can't create any devices or assets with the minimal version of the library. These have to be created manually on the website.

### for regular

```C
ATTDevice Device(deviceId, clientId, clientKey);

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
As in the previous example, the first line creates the object that provides the connection to the cloud. It should also be placed somewhere at the top of your sketch, outside of any function (it's a global). The clientId & clientKey parameters (both are char*) can be found on the [IOT website](beta.smartliving.io). They are assigned to you when you create your account. An additional parameter for this version is the id of the device (char*) that represents your arduino in the IOT platform.  For this library, the device has to be created manually in the IOT website. After you've done that, you can copy and paste the id in your script.

[insert picture of website]

In the 'setup' part of your sketch, you initialize the connection with the IOT platform by calling 'Connect'. This expects the mac address of your ethernet card (byte[]) and the name of the HTTP server that it should use.

[insert picture of website]
### for gateway

```
ATTGateway Gateway(clientId, clientKey); 
```
The next line creates the object that provides the connection to the cloud. The clientId & clientKey parameters are available from within the website. They are assigned to you when you create your account.

[insert picture of website]

## Creating devices
Available with the API versions:

1. [gateway] (Gateway API)
In the gateway version of the api, it is possible to dynamically create devices from within your script. This effectively turns your arduino into a gateway for other devices. At the moment, only 'xbee' devices are supported. So with the 'gateway' version of the library, you are able to connect multiple xbees to the ATT platform. 
To create a device from within your script, you should use a statement like:

```C
Gateway.AddDevice(devId, "The name of the device", "The description of the device"); 
```   


## Creating assets
Available with the API versions:

1. [gateway] (Gateway API)
2. [regular] (Regular API)

## Using assets
### Send data
Available with the API versions:

1. [Minimal] (Minimal API)
2. [regular] (Regular API)
3. [gateway] (Gateway API)

### receive data
Available with the API versions:

1. [Minimal] (Minimal API)
2. [regular] (Regular API)
