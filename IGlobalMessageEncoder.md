## Contents
- [Encode``1(message)](#KubeMQ-Contract-Interfaces-IGlobalMessageEncoder-0 'KubeMQ.Contract.Interfaces.IGlobalMessageEncoder.Encode``1(message)')
- [Decode``1(stream)](#KubeMQ-Contract-Interfaces-IGlobalMessageEncoder-1 'KubeMQ.Contract.Interfaces.IGlobalMessageEncoder.Decode``1(stream)')

<a name="KubeMQ-Contract-Interfaces-IGlobalMessageEncoder-"></a>
## IGlobalMessageEncoder `type`

##### Namespace

KubeMQ.Contract.Interfaces

##### Summary

An implementation of this is used to encode/decode message bodies when 
            specified for a connection.  This is to allow for an override of the 
            default encoding of Json for the messages.

<a name="KubeMQ-Contract-Interfaces-IGlobalMessageEncoder-0"></a>
### Encode``1(message) `method`

##### Summary

Called to encode a message into a byte array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:``0](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:``0 'T:``0') | The message being encoded |


<a name="KubeMQ-Contract-Interfaces-IGlobalMessageEncoder-1"></a>
### Decode``1(stream) `method`

##### Summary

Called to decode a message from a byte array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [T:System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'T:System.IO.Stream') | A stream representing the byte array data that was transmitted as the message body in KubeMQ |


