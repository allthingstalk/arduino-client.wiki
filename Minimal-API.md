# Class ATTDevice
Represents the cloud platform. Create an instance of this class in your script to get access to the IOT platform.

This class is able to send values to the IOT platform.  Values coming in from the IOT platform to your device can be processed through the callback function that you specify while creating the pub-sub client.
## constructors
`ATTDevice(String deviceId, String clientId);`

_parameters:_

1. deviceId: the id of the device that you have manually created on the IOT platform.
2. clientId: the account id. This identifies you as the owner of the device.

##functions
`void Subscribe(byte[] mac, PubSubClient& mqttclient);`

Sets up everything for the pub-sub client: initialize the ethernet library, create the connection, provide the credentials and register for any possible incoming data.

_parameters:_

1. mac: the mac address of the ethernet shield/arduino. This is used to initialize the Ethernet library.
2. mqttclient: the pub-sub object that you already created in your sketch (but not yet initiated) and which should be used for all mqtt communication with the IOT platform.

`void Send(String value, char assetId);`

send a data value to the cloud server for the asset with the specified id as provided by the IOT platform.

_parameters:_

1. value: the value to send in the form of a string. So a boolean is sent as 'true' or 'false', an integer can be sent as '1' and a fload as '1.1'.
2. assetId: the id of the asset to send the value to. You can get the last character of the id of the asset from the IOT platform after you have manually created the asset.

`void Process();`

This function should be called at the end of the 'loop' function in your script. It is responsible for retrieving any data sent from the IOT platform to your device.