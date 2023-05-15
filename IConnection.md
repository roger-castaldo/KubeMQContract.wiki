## Contents
- [IConnectionBase](#KubeMQ-Contract-Interfaces-IConnectionBase- 'KubeMQ.Contract.Interfaces.IConnectionBase')
  - [Ping](#KubeMQ-Contract-Interfaces-IConnectionBase-0 'KubeMQ.Contract.Interfaces.IConnectionBase.Ping')
  - [Unsubscribe(id)](#KubeMQ-Contract-Interfaces-IConnectionBase-1 'KubeMQ.Contract.Interfaces.IConnectionBase.Unsubscribe(id)')
- [IPubSubConnection](#KubeMQ-Contract-Interfaces-IPubSubConnection- 'KubeMQ.Contract.Interfaces.IPubSubConnection')
  - [Send(message,cancellationToken,channel,tagCollection,)](#KubeMQ-Contract-Interfaces-IPubSubConnection-0 'KubeMQ.Contract.Interfaces.IPubSubConnection.Send(message,cancellationToken,channel,tagCollection,)')
  - [Subscribe(messageRecieved,errorRecieved,cancellationToken,channel,group,storageOffset,messageReadStyle)](#KubeMQ-Contract-Interfaces-IPubSubConnection-1 'KubeMQ.Contract.Interfaces.IPubSubConnection.Subscribe(messageRecieved,errorRecieved,cancellationToken,channel,group,storageOffset,messageReadStyle)')
- [IRPCConnection](#KubeMQ-Contract-Interfaces-IRPCConnection- 'KubeMQ.Contract.Interfaces.IRPCConnection')
  - [SendRPC(message,cancellationToken,channel,tagCollection,timeout,type,)](#KubeMQ-Contract-Interfaces-IRPCConnection-0 'KubeMQ.Contract.Interfaces.IRPCConnection.SendRPC(message,cancellationToken,channel,tagCollection,timeout,type,)')
  - [SubscribeRPC(processMessage,errorRecieved,cancellationToken,channel,group,commandType,)](#KubeMQ-Contract-Interfaces-IRPCConnection-1 'KubeMQ.Contract.Interfaces.IRPCConnection.SubscribeRPC(processMessage,errorRecieved,cancellationToken,channel,group,commandType,)')
- [IQueueConnection](#KubeMQ-Contract-Interfaces-IQueueConnection- 'KubeMQ.Contract.Interfaces.IQueueConnection')
  - [EnqueueMessage(message,cancellationToken,channel,tagCollection,expirationSeconds,delaySeconds,maxQueueSize,maxQueueChannel,)](#KubeMQ-Contract-Interfaces-IQueueConnection-0 'KubeMQ.Contract.Interfaces.IQueueConnection.EnqueueMessage(message,cancellationToken,channel,tagCollection,expirationSeconds,delaySeconds,maxQueueSize,maxQueueChannel,)')
  - [EnqueueMessages(messages,cancellationToken,channel,tagCollection,expirationSeconds,delaySeconds,maxQueueSize,maxQueueChannel,)](#KubeMQ-Contract-Interfaces-IQueueConnection-1 'KubeMQ.Contract.Interfaces.IQueueConnection.EnqueueMessages(messages,cancellationToken,channel,tagCollection,expirationSeconds,delaySeconds,maxQueueSize,maxQueueChannel,)')
  - [SubscribeToQueue(cancellationToken,channel)](#KubeMQ-Contract-Interfaces-IQueueConnection-2 'KubeMQ.Contract.Interfaces.IQueueConnection.SubscribeToQueue(cancellationToken,channel)')

<a name="KubeMQ-Contract-Interfaces-IConnectionBase-"></a>
## IConnectionBase `type`

##### Namespace

KubeMQ.Contract.Interfaces

##### Summary

Houses the basis of a connection to a KubeMQ host

<a name="KubeMQ-Contract-Interfaces-IConnectionBase-0"></a>
### Ping `method`

##### Summary

Called to Ping the host and get status information

<a name="KubeMQ-Contract-Interfaces-IConnectionBase-1"></a>
### Unsubscribe(id) `method`

##### Summary

Called to remove a subscription from the connection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | [T:System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'T:System.Guid') | The unique id that was provided by the subscribe call |

<a name="KubeMQ-Contract-Interfaces-IPubSubConnection-"></a>
## IPubSubConnection `type`

##### Namespace

KubeMQ.Contract.Interfaces

##### Summary

Houses a Pub/Sub connection to a KubeMQ host and is used to Send and Recieve messages

<a name="KubeMQ-Contract-Interfaces-IPubSubConnection-0"></a>
### Send(message,cancellationToken,channel,tagCollection,) `method`

##### Summary

Called to Send a Message in a Pub/Sub style

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:``0](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:``0 'T:``0') | The message being sent |
| cancellationToken | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') | A cancellation token to allow for cancelling the tranmission |
| channel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| tagCollection | [T:System.Collections.Generic.Dictionary{System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary{System.String 'T:System.Collections.Generic.Dictionary{System.String') | A set of key value pairs to me transmitted as headers attached to the message |
|  | [T:System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String} 'T:System.String}') |  |


<a name="KubeMQ-Contract-Interfaces-IPubSubConnection-1"></a>
### Subscribe(messageRecieved,errorRecieved,cancellationToken,channel,group,storageOffset,messageReadStyle) `method`

##### Summary

Called to create a subscription to a Pub/Sub style Event channel

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| messageRecieved | [T:System.Action{KubeMQ.Contract.Interfaces.IMessage{``0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action{KubeMQ.Contract.Interfaces.IMessage{``0}} 'T:System.Action{KubeMQ.Contract.Interfaces.IMessage{``0}}') | The callback to be called when a message is recieved |
| errorRecieved | [T:System.Action{System.Exception}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action{System.Exception} 'T:System.Action{System.Exception}') | The callback to be called if an error is recieved |
| cancellationToken | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') | A cancellation token used to stop the subscription |
| channel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| group | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of a group to be subscribed as, this is used if there is more than one instance of a listener (multiple pods).  The messages will be round robined inside each group. |
| storageOffset | [T:System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'T:System.Int64') | A supplied value if there is a messageReadStyle specified that requires an X number |
| messageReadStyle | [T:System.Nullable{KubeMQ.Contract.MessageReadStyle}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{KubeMQ.Contract.MessageReadStyle} 'T:System.Nullable{KubeMQ.Contract.MessageReadStyle}') | A specific read style, will override the StoredMessage property, if the Channel being subscribed to has storage. |

<a name="KubeMQ-Contract-Interfaces-IRPCConnection-"></a>
## IRPCConnection `type`

##### Namespace

KubeMQ.Contract.Interfaces

##### Summary

Houses a RPC connection to a KubeMQ host and is used to Send and Recieve messages

<a name="KubeMQ-Contract-Interfaces-IRPCConnection-0"></a>
### SendRPC(message,cancellationToken,channel,tagCollection,timeout,type,) `method`

##### Summary

Called to send a Message in RPC style where a response is expected

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:``0](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:``0 'T:``0') | The message being sent |
| cancellationToken | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') | A cancellation token to allow for cancelling the tranmission |
| channel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| tagCollection | [T:System.Collections.Generic.Dictionary{System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary{System.String 'T:System.Collections.Generic.Dictionary{System.String') | A set of key value pairs to me transmitted as headers attached to the message |
| timeout | [T:System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String} 'T:System.String}') | The number of milliseconds to wait for a response (default 5000 unless specified on the class) |
| type | [T:System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{System.Int32} 'T:System.Nullable{System.Int32}') | The RPC type to use, these must match on sender and reciever.  If this is not specified here, the RPCCommandType attribute is expected on T |
|  | [T:System.Nullable{KubeMQ.Contract.RPCType}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{KubeMQ.Contract.RPCType} 'T:System.Nullable{KubeMQ.Contract.RPCType}') |  |


<a name="KubeMQ-Contract-Interfaces-IRPCConnection-1"></a>
### SubscribeRPC(processMessage,errorRecieved,cancellationToken,channel,group,commandType,) `method`

##### Summary

Called to create a subscription to a RPC style Event channel

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| processMessage | [T:System.Func{KubeMQ.Contract.Interfaces.IMessage{``0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func{KubeMQ.Contract.Interfaces.IMessage{``0} 'T:System.Func{KubeMQ.Contract.Interfaces.IMessage{``0}') | The callback to be called when a message is recieved and a response is needed |
| errorRecieved | [T:KubeMQ.Contract.TaggedResponse{}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:KubeMQ.Contract.TaggedResponse{}} 'T:KubeMQ.Contract.TaggedResponse{}}') | The callback to be called if an error is recieved |
| cancellationToken | [T:System.Action{System.Exception}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action{System.Exception} 'T:System.Action{System.Exception}') | A cancellation token used to stop the subscription |
| channel | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| group | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of a group to be subscribed as, this is used if there is more than one instance of a listener (multiple pods).  The messages will be round robined inside each group. |
| commandType | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | A specific RPCType, this will override the one specified by the RPCommandType attribute.  WARNING: these values must match on both the sender and reciever. |
|  | [T:System.Nullable{KubeMQ.Contract.RPCType}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{KubeMQ.Contract.RPCType} 'T:System.Nullable{KubeMQ.Contract.RPCType}') |  |

<a name="KubeMQ-Contract-Interfaces-IQueueConnection-"></a>
## IQueueConnection `type`

##### Namespace

KubeMQ.Contract.Interfaces

##### Summary

Houses a Queue connection to a KubeMQ host and is used to Send and Recieve messages

<a name="KubeMQ-Contract-Interfaces-IQueueConnection-0"></a>
### EnqueueMessage(message,cancellationToken,channel,tagCollection,expirationSeconds,delaySeconds,maxQueueSize,maxQueueChannel,) `method`

##### Summary

Called to add a message to a Queue

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:``0](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:``0 'T:``0') | The message being sent |
| cancellationToken | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') | A cancellation token to allow for cancelling the tranmission |
| channel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| tagCollection | [T:System.Collections.Generic.Dictionary{System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary{System.String 'T:System.Collections.Generic.Dictionary{System.String') | A set of key value pairs to me transmitted as headers attached to the message |
| expirationSeconds | [T:System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String} 'T:System.String}') | The number of seconds to keep the message in the queue before expiring.  This will override the value specified in the MessageQueuePolicy attribute if specified on T |
| delaySeconds | [T:System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{System.Int32} 'T:System.Nullable{System.Int32}') | The number of seconds to delay the message before adding it to the queue.  This will override the value specified in the MessageQueuePolicy attribute if specified on T |
| maxQueueSize | [T:System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{System.Int32} 'T:System.Nullable{System.Int32}') | The maximum number of messages allowed in the queue before adding to the maxQueueChannel.  This will override the value specified in the MessageQueuePolicy attribute if specified on T |
| maxQueueChannel | [T:System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{System.Int32} 'T:System.Nullable{System.Int32}') | The channel to place messages in after the queue size is exceeded.  This will override the value specified in the MessageQueuePolicy attribute if specified on T |
|  | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') |  |


<a name="KubeMQ-Contract-Interfaces-IQueueConnection-1"></a>
### EnqueueMessages(messages,cancellationToken,channel,tagCollection,expirationSeconds,delaySeconds,maxQueueSize,maxQueueChannel,) `method`

##### Summary

Called to add a batch of messages to a Queue

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| messages | [T:System.Collections.Generic.IEnumerable{``0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable{``0} 'T:System.Collections.Generic.IEnumerable{``0}') | The messages being sent |
| cancellationToken | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') | A cancellation token to allow for cancelling the tranmission |
| channel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| tagCollection | [T:System.Collections.Generic.Dictionary{System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary{System.String 'T:System.Collections.Generic.Dictionary{System.String') | A set of key value pairs to me transmitted as headers attached to the message |
| expirationSeconds | [T:System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String} 'T:System.String}') | The number of seconds to keep the message in the queue before expiring.  This will override the value specified in the MessageQueuePolicy attribute if specified on T |
| delaySeconds | [T:System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{System.Int32} 'T:System.Nullable{System.Int32}') | The number of seconds to delay the message before adding it to the queue.  This will override the value specified in the MessageQueuePolicy attribute if specified on T |
| maxQueueSize | [T:System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{System.Int32} 'T:System.Nullable{System.Int32}') | The maximum number of messages allowed in the queue before adding to the maxQueueChannel.  This will override the value specified in the MessageQueuePolicy attribute if specified on T |
| maxQueueChannel | [T:System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{System.Int32} 'T:System.Nullable{System.Int32}') | The channel to place messages in after the queue size is exceeded.  This will override the value specified in the MessageQueuePolicy attribute if specified on T |
|  | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') |  |


<a name="KubeMQ-Contract-Interfaces-IQueueConnection-2"></a>
### SubscribeToQueue(cancellationToken,channel) `method`

##### Summary

Called to create a subscription to a Queue style Event channel

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cancellationToken | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') | A cancellation token used to stop the subscription |
| channel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
