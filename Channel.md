This represents a message in Revolution.

|Properties|Methods|
|-|-|
|<ul><li>server</li></ul>|<li>send</li><li>fetch_messages</li>|

## Properties
### .server
The server that the channel is in.

**Type:** [[Server]]

## Methods
### .send(message)
Sends a message in the channel

|Parameter|Type|
|-|-|
|message|String|

**Returns:** Promise<>

### .fetch_messages()
Fetches the messages in the channel.

|Parameter|Type|
|-|-|

**Returns:** Promise<Array<[[Message]]>>
