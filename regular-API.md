# Class ATTDevice
Represents the cloud platform. Create an instance of this class in your script to get access to the IOT platform.

This class is able to create assets and send values to the IOT platform.  Values coming in from the IOT platform to your device can be processed through the callback function that you specify while creating the pub-sub client.
## constructors
`ATTDevice(String deviceId, String clientId, String clientKey);`

_parameters:_

1. deviceId: the id of the device that you have manually created on the IOT platform.
2. clientId: the account id. This identifies you as the owner of the device.
3. clientKey: the key that accompanies your account. It is used as a security token for http calls.

##functions
`bool Connect(byte mac[], char httpServer[]);`

connect with the http server. This should be the firs call you do in the init section of the sketch before trying to create any assets.

_parameters:_

1. mac: the mac address of your arduino. It is used to initialize DHCP for Ethernet.
2. httpServer: the name of the http server to connect to.

returns 'true' if the operation was successful, otherwise false.

`void AddAsset(int pin, String name, String description, bool isActuator, String type);`

create or update the specified asset. Call this function after calling 'Connect' for each asset that you want to use.

_parameters:_

1. pin: the pin number of the asset. For instance 1, or 2. The pin number may correspond to the actual pin number on the arduino, but that's not manditory. Each asset though, should have a unique value for this parameter within your script. 
2. name: the name that the asset should have. This is a free form string.
3. description: a possible description of the asset.
4. isActuator: 'true' if it is possible to send values from the IOT platform to the asset. Use 'false' if it can only measure values and send them to the cloud. Note: actuators can also send values from the device to the IOT platform.
5. type: The value type that the asset works with. Possible values can be: 'integer', 'double', 'boolean', 'dateTime' (for allowed formats, see [here](http://msdn.microsoft.com/en-us/library/system.datetime.parse%28v=vs.110%29.aspx#StringToParse)), 'timeStamp' (for allowed formats, see [here](http://msdn.microsoft.com/en-us/library/se73z7b9%28v=vs.110%29.aspx)), 'string'.  
Alternatively, you can now also specify the entire [profile](http://docs-dev.smartliving.io/about/profiles/) of the asset. Ex: '{"type": "boolean"}'

`void Subscribe(PubSubClient& mqttclient);`

Sets up everything for the pub-sub client: create the connection, provide the credentials and register for any possible incoming data.

_parameters:_

1. mqttclient: the pub-sub object that you already created in your sketch (but not yet initiated) and which should be used for all mqtt communication with the IOT platform.

`void Send(String value, int pin);`

send a data value to the cloud server for the asset with the specified id as provided by the IOT platform.

_parameters:_

1. value: the value to send in the form of a string. So a boolean is sent as 'true' or 'false', an integer can be sent as '1' and a fload as '1.1'. You can now also send json values, formatted as a string. This can only be done when the asset has a complex type (a json structure with multiple fields). Ex: "{'x':1,'y':2}"
2. pin: the pin number of the asset to send the value to. This is the local id that you used while creating/updating the asset through the function 'AddAsset' Ex: '1'.

`void Process();`

This function should be called at the end of the 'loop' function in your script. It is responsible for retrieving any data sent from the IOT platform to your device.