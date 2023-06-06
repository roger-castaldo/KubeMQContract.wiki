## Contents
- [Encode(message)](#KubeMQ-Contract-Interfaces-Messages-IMessageEncoder`1-0 'KubeMQ.Contract.Interfaces.Messages.IMessageEncoder`1.Encode(message)')
- [Decode(stream)](#KubeMQ-Contract-Interfaces-Messages-IMessageEncoder`1-1 'KubeMQ.Contract.Interfaces.Messages.IMessageEncoder`1.Decode(stream)')

<a name="KubeMQ-Contract-Interfaces-Messages-IMessageEncoder`1-"></a>
## IMessageEncoder`1 `type`

##### Namespace

KubeMQ.Contract.Interfaces.Messages

##### Summary

Used to define a specific encoder for the message type of T
            This is used to override the default Json and the Global one for the connection if specified

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
|  | ---- |  |


<a name="KubeMQ-Contract-Interfaces-Messages-IMessageEncoder`1-0"></a>
### Encode(message) `method`

##### Summary

Called to encode the message into a byte array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:`0](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:`0 'T:`0') | The message value to encode |

<a name="KubeMQ-Contract-Interfaces-Messages-IMessageEncoder`1-1"></a>
### Decode(stream) `method`

##### Summary

Called to decode the message from a byte stream into the specified type

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [T:System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'T:System.IO.Stream') | The byte stream containing the encoded message |


