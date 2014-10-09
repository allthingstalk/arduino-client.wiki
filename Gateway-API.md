# Class ATTDevice
Represents the cloud platform. Create an instance of this class in your script to get access to the IOT platform.

This class is able to create devices, assets and send values to the IOT platform.  Values coming in from the IOT platform to your device can be processed through the callback function that you specify while creating the pub-sub client.

This class should be used in sketches that work with an xbee in order to provide internet connection to other xbee enabled devices.
## constructors
`ATTDevice(String clientId, String clientKey);`

_parameters:_

1. clientId: the account id. This identifies you as the owner of the device.
2. clientKey: the key that accompanies your account. It is used as a security token for http calls.

##functions
`bool Connect(byte mac[], char httpServer[]);`

connect with the http server. This should be the firs call you do in the init section of the sketch before trying to create any assets.

_parameters:_

1. mac: the mac address of your arduino. It is used to initialize DHCP for Ethernet.
2. httpServer: the name of the http server to connect to.

returns 'true' if the operation was successful, otherwise false.

`void AddDevice(String deviceId, String name, String description);`

creates a new device in the IOT platform.  The deviceId should be the mac address of the xbee device that connected to the gateway. This function will fail if the device already exists. Use 'DeviceExists' to check if the device needs to be created or not.

_parameters:_

1. deviceId: the id of the device that should be created. This should be a unique value within the IOT platform. Currently, only xbee mac addresses should be used for this value.
2. name: the name of the device that should be created.
3. description: a description for the device.

`bool DeviceExists(String deviceId);`
Checks if a device with the specified id already exists in the IOT platform. Use this function to verify if you still need to create the device or not.

_parameters:_

1. deviceId: the id of the device that should be created. This should be a unique value within the IOT platform. Currently, only xbee mac addresses should be used for this value.

`void AddAsset(String deviceId, String id, String name, String description, bool isActuator, String type);`

create or update the specified asset. Call this function after calling 'Connect' for each asset that you want to use.

_parameters:_

1. deviceId: the id of the device that should be created. This should be a unique value within the IOT platform. Currently, only xbee mac addresses should be used for this value.
2. id: the local id of the asset. For instance '1', or '2'. Each asset should have a unique id within your script.
3. name: the name that the asset should have. This is a free form string.
4. description: a possible description of the asset.
5. isActuator: 'true' if it is possible to send values from the IOT platform to the asset. Use 'false' if it can only measure values and send them to the cloud. Note: actuators can also send values from the device to the IOT platform.
6. type: The value type that the asset works with. Possible values can be: 'int', 'double', 'bool', 'dateTime', 'timeStamp', 'string'

`void Subscribe(PubSubClient& mqttclient);`

Sets up everything for the pub-sub client: create the connection, provide the credentials and register for any possible incoming data.

_parameters:_

1. mqttclient: the pub-sub object that you already created in your sketch (but not yet initiated) and which should be used for all mqtt communication with the IOT platform.

`void Send(String deviceId, String value, String assetId);`

send a data value to the cloud server for the asset with the specified id as provided by the IOT platform.

_parameters:_

1. deviceId: the id of the device that should be created. This should be a unique value within the IOT platform. Currently, only xbee mac addresses should be used for this value.
2. value: the value to send in the form of a string. So a boolean is sent as 'true' or 'false', an integer can be sent as '1' and a fload as '1.1'.
3. assetId: the id of the asset to send the value to. This is the local id that you used while creating/updating the asset through the function 'AddAsset' Ex: '1'.

`void Process();`

This function should be called at the end of the 'loop' function in your script. It is responsible for retrieving any data sent from the IOT platform to your device.