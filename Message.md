This represents a message in Revolution.

|Properties|Methods|
|-|-|
|<ul><li>content</li><li>sent_by</li><li>channel</li></ul>|<li>reply</li>|

## Properties
### .content
The content of the message.

**Type:** String
### .sent_by
The name of the author of the message.

**Type:** String
### .channel
The channel that the channel is in.

**Type:** [[Channel]]

## Methods
### .reply(message)
Sends a message in the channel channel as the message.

|Parameter|Type|
|-|-|
|message|String|

**Returns:** Promise<>
