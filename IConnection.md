## Contents
- [IConnectionBase](#KubeMQ-Contract-Interfaces-Connections-IConnectionBase- 'KubeMQ.Contract.Interfaces.Connections.IConnectionBase')
  - [Ping](#KubeMQ-Contract-Interfaces-Connections-IConnectionBase-0 'KubeMQ.Contract.Interfaces.Connections.IConnectionBase.Ping')
  - [Unsubscribe(id)](#KubeMQ-Contract-Interfaces-Connections-IConnectionBase-1 'KubeMQ.Contract.Interfaces.Connections.IConnectionBase.Unsubscribe(id)')
- [IPubSubConnection](#KubeMQ-Contract-Interfaces-Connections-IPubSubConnection- 'KubeMQ.Contract.Interfaces.Connections.IPubSubConnection')
  - [Send``1(message,channel,tagCollection,cancellationToken,)](#KubeMQ-Contract-Interfaces-Connections-IPubSubConnection-0 'KubeMQ.Contract.Interfaces.Connections.IPubSubConnection.Send``1(message,channel,tagCollection,cancellationToken,)')
  - [Subscribe``1(messageRecieved,errorRecieved,channel,group,storageOffset,messageReadStyle,cancellationToken)](#KubeMQ-Contract-Interfaces-Connections-IPubSubConnection-1 'KubeMQ.Contract.Interfaces.Connections.IPubSubConnection.Subscribe``1(messageRecieved,errorRecieved,channel,group,storageOffset,messageReadStyle,cancellationToken)')
- [IPubSubStreamConnection](#KubeMQ-Contract-Interfaces-Connections-IPubSubStreamConnection- 'KubeMQ.Contract.Interfaces.Connections.IPubSubStreamConnection')
  - [CreateStream``1(channel)](#KubeMQ-Contract-Interfaces-Connections-IPubSubStreamConnection-0 'KubeMQ.Contract.Interfaces.Connections.IPubSubStreamConnection.CreateStream``1(channel)')
  - [SubscribeToStream``1(errorRecieved,cancellationToken,channel,group,storageOffset,messageReadStyle)](#KubeMQ-Contract-Interfaces-Connections-IPubSubStreamConnection-1 'KubeMQ.Contract.Interfaces.Connections.IPubSubStreamConnection.SubscribeToStream``1(errorRecieved,cancellationToken,channel,group,storageOffset,messageReadStyle)')
- [IQueueConnection](#KubeMQ-Contract-Interfaces-Connections-IQueueConnection- 'KubeMQ.Contract.Interfaces.Connections.IQueueConnection')
  - [EnqueueMessage``1(message,cancellationToken,channel,tagCollection,expirationSeconds,delaySeconds,maxQueueSize,maxQueueChannel,)](#KubeMQ-Contract-Interfaces-Connections-IQueueConnection-0 'KubeMQ.Contract.Interfaces.Connections.IQueueConnection.EnqueueMessage``1(message,cancellationToken,channel,tagCollection,expirationSeconds,delaySeconds,maxQueueSize,maxQueueChannel,)')
  - [EnqueueMessages``1(messages,cancellationToken,channel,tagCollection,expirationSeconds,delaySeconds,maxQueueSize,maxQueueChannel,)](#KubeMQ-Contract-Interfaces-Connections-IQueueConnection-1 'KubeMQ.Contract.Interfaces.Connections.IQueueConnection.EnqueueMessages``1(messages,cancellationToken,channel,tagCollection,expirationSeconds,delaySeconds,maxQueueSize,maxQueueChannel,)')
  - [SubscribeToQueue``1(cancellationToken,channel)](#KubeMQ-Contract-Interfaces-Connections-IQueueConnection-2 'KubeMQ.Contract.Interfaces.Connections.IQueueConnection.SubscribeToQueue``1(cancellationToken,channel)')
- [IRPCCommandConnection](#KubeMQ-Contract-Interfaces-Connections-IRPCCommandConnection- 'KubeMQ.Contract.Interfaces.Connections.IRPCCommandConnection')
  - [SendRPCCommand``1(message,channel,tagCollection,timeout,cancellationToken,)](#KubeMQ-Contract-Interfaces-Connections-IRPCCommandConnection-0 'KubeMQ.Contract.Interfaces.Connections.IRPCCommandConnection.SendRPCCommand``1(message,channel,tagCollection,timeout,cancellationToken,)')
  - [SubscribeRPCCommand``1(processMessage,errorRecieved,channel,group,cancellationToken,)](#KubeMQ-Contract-Interfaces-Connections-IRPCCommandConnection-1 'KubeMQ.Contract.Interfaces.Connections.IRPCCommandConnection.SubscribeRPCCommand``1(processMessage,errorRecieved,channel,group,cancellationToken,)')
- [IRPCQueryConnection](#KubeMQ-Contract-Interfaces-Connections-IRPCQueryConnection- 'KubeMQ.Contract.Interfaces.Connections.IRPCQueryConnection')
  - [SendRPCQuery``2(message,channel,tagCollection,timeout,cancellationToken,)](#KubeMQ-Contract-Interfaces-Connections-IRPCQueryConnection-0 'KubeMQ.Contract.Interfaces.Connections.IRPCQueryConnection.SendRPCQuery``2(message,channel,tagCollection,timeout,cancellationToken,)')
  - [SubscribeRPCQuery``2(processMessage,errorRecieved,channel,group,cancellationToken,)](#KubeMQ-Contract-Interfaces-Connections-IRPCQueryConnection-1 'KubeMQ.Contract.Interfaces.Connections.IRPCQueryConnection.SubscribeRPCQuery``2(processMessage,errorRecieved,channel,group,cancellationToken,)')

<a name="KubeMQ-Contract-Interfaces-Connections-IConnectionBase-"></a>
## IConnectionBase `type`

##### Namespace

KubeMQ.Contract.Interfaces.Connections

##### Summary

Houses the basis of a connection to a KubeMQ host

<a name="KubeMQ-Contract-Interfaces-Connections-IConnectionBase-0"></a>
### Ping `method`

##### Summary

Called to Ping the host and get status information

<a name="KubeMQ-Contract-Interfaces-Connections-IConnectionBase-1"></a>
### Unsubscribe(id) `method`

##### Summary

Called to remove a subscription from the connection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | [T:System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'T:System.Guid') | The unique id that was provided by the subscribe call |


<a name="KubeMQ-Contract-Interfaces-Connections-IPubSubConnection-"></a>
## IPubSubConnection `type`

##### Namespace

KubeMQ.Contract.Interfaces.Connections

##### Summary

Houses a Pub/Sub connection to a KubeMQ host and is used to Send and Recieve messages

<a name="KubeMQ-Contract-Interfaces-Connections-IPubSubConnection-0"></a>
### Send``1(message,channel,tagCollection,cancellationToken,) `method`

##### Summary

Called to Send a Message in a Pub/Sub style

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:``0](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:``0 'T:``0') | The message being sent |
| channel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| tagCollection | [T:System.Collections.Generic.Dictionary{System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary{System.String 'T:System.Collections.Generic.Dictionary{System.String') | A set of key value pairs to me transmitted as headers attached to the message |
| cancellationToken | [T:System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String} 'T:System.String}') | A cancellation token to allow for cancelling the tranmission |
|  | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') |  |


<a name="KubeMQ-Contract-Interfaces-Connections-IPubSubConnection-1"></a>
### Subscribe``1(messageRecieved,errorRecieved,channel,group,storageOffset,messageReadStyle,cancellationToken,) `method`

##### Summary

Called to create a subscription to a Pub/Sub style Event channel

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| messageRecieved | [T:System.Func{KubeMQ.Contract.Interfaces.Messages.IMessage{``0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func{KubeMQ.Contract.Interfaces.Messages.IMessage{``0} 'T:System.Func{KubeMQ.Contract.Interfaces.Messages.IMessage{``0}') | The callback to be called when a message is recieved |
| errorRecieved | [T:System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task} 'T:System.Threading.Tasks.Task}') | The callback to be called if an error is recieved |
| channel | [T:System.Action{System.Exception}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action{System.Exception} 'T:System.Action{System.Exception}') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| group | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of a group to be subscribed as, this is used if there is more than one instance of a listener (multiple pods).  The messages will be round robined inside each group. |
| storageOffset | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | A supplied value if there is a messageReadStyle specified that requires an X number |
| messageReadStyle | [T:System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'T:System.Int64') | A specific read style, will override the StoredMessage property, if the Channel being subscribed to has storage. |
| cancellationToken | [T:System.Nullable{KubeMQ.Contract.MessageReadStyle}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{KubeMQ.Contract.MessageReadStyle} 'T:System.Nullable{KubeMQ.Contract.MessageReadStyle}') | A cancellation token used to stop the subscription |
|  | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') |  |


<a name="KubeMQ-Contract-Interfaces-Connections-IPubSubStreamConnection-"></a>
## IPubSubStreamConnection `type`

##### Namespace

KubeMQ.Contract.Interfaces.Connections

##### Summary

Houses the calls to create a Publish or Subscribe Stream using the connection options provided.

<a name="KubeMQ-Contract-Interfaces-Connections-IPubSubStreamConnection-0"></a>
### CreateStream``1(channel) `method`

##### Summary

Called to create a Writable Message Stream in a Pub/Sub style

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| channel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |


<a name="KubeMQ-Contract-Interfaces-Connections-IPubSubStreamConnection-1"></a>
### SubscribeToStream``1(errorRecieved,cancellationToken,channel,group,storageOffset,messageReadStyle) `method`

##### Summary

Called to create a Readable Message Stream in a Pub/Sub style

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| errorRecieved | [T:System.Action{System.Exception}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action{System.Exception} 'T:System.Action{System.Exception}') | An action to be called when an error is recieved from the subscription |
| cancellationToken | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') | A cancellation token used to stop the subscription |
| channel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| group | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of a group to be subscribed as, this is used if there is more than one instance of a listener (multiple pods).  The messages will be round robined inside each group. |
| storageOffset | [T:System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'T:System.Int64') | A supplied value if there is a messageReadStyle specified that requires an X number |
| messageReadStyle | [T:System.Nullable{KubeMQ.Contract.MessageReadStyle}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{KubeMQ.Contract.MessageReadStyle} 'T:System.Nullable{KubeMQ.Contract.MessageReadStyle}') | A specific read style, will override the StoredMessage property, if the Channel being subscribed to has storage. |


<a name="KubeMQ-Contract-Interfaces-Connections-IQueueConnection-"></a>
## IQueueConnection `type`

##### Namespace

KubeMQ.Contract.Interfaces.Connections

##### Summary

Houses a Queue connection to a KubeMQ host and is used to Send and Recieve messages

<a name="KubeMQ-Contract-Interfaces-Connections-IQueueConnection-0"></a>
### EnqueueMessage``1(message,cancellationToken,channel,tagCollection,expirationSeconds,delaySeconds,maxQueueSize,maxQueueChannel,) `method`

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


<a name="KubeMQ-Contract-Interfaces-Connections-IQueueConnection-1"></a>
### EnqueueMessages``1(messages,cancellationToken,channel,tagCollection,expirationSeconds,delaySeconds,maxQueueSize,maxQueueChannel,) `method`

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


<a name="KubeMQ-Contract-Interfaces-Connections-IQueueConnection-2"></a>
### SubscribeToQueue``1(cancellationToken,channel) `method`

##### Summary

Called to create a subscription to a Queue style Event channel

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cancellationToken | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') | A cancellation token used to stop the subscription |
| channel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |


<a name="KubeMQ-Contract-Interfaces-Connections-IRPCCommandConnection-"></a>
## IRPCCommandConnection `type`

##### Namespace

KubeMQ.Contract.Interfaces.Connections

##### Summary

Houses a RPC connection to a KubeMQ host and is used to Send and Recieve messages

<a name="KubeMQ-Contract-Interfaces-Connections-IRPCCommandConnection-0"></a>
### SendRPCCommand``1(message,channel,tagCollection,timeout,cancellationToken,) `method`

##### Summary

Called to send a Message in RPC style where a response is expected

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:``0](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:``0 'T:``0') | The message being sent |
| channel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| tagCollection | [T:System.Collections.Generic.Dictionary{System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary{System.String 'T:System.Collections.Generic.Dictionary{System.String') | A set of key value pairs to me transmitted as headers attached to the message |
| timeout | [T:System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String} 'T:System.String}') | The number of milliseconds to wait for a response (default 5000 unless specified on the class) |
| cancellationToken | [T:System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{System.Int32} 'T:System.Nullable{System.Int32}') | A cancellation token to allow for cancelling the tranmission |
|  | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') |  |


<a name="KubeMQ-Contract-Interfaces-Connections-IRPCCommandConnection-1"></a>
### SubscribeRPCCommand``1(processMessage,errorRecieved,channel,group,cancellationToken,) `method`

##### Summary

Called to create a subscription to a RPC style Event channel

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| processMessage | [T:System.Func{KubeMQ.Contract.Interfaces.Messages.IMessage{``0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func{KubeMQ.Contract.Interfaces.Messages.IMessage{``0} 'T:System.Func{KubeMQ.Contract.Interfaces.Messages.IMessage{``0}') | The callback to be called when a message is recieved and a response is needed |
| errorRecieved | [T:System.Threading.Tasks.Task{KubeMQ.Contract.TaggedResponse{System.Boolean}}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task{KubeMQ.Contract.TaggedResponse{System.Boolean}}} 'T:System.Threading.Tasks.Task{KubeMQ.Contract.TaggedResponse{System.Boolean}}}') | The callback to be called if an error is recieved |
| channel | [T:System.Action{System.Exception}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action{System.Exception} 'T:System.Action{System.Exception}') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| group | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of a group to be subscribed as, this is used if there is more than one instance of a listener (multiple pods).  The messages will be round robined inside each group. |
| cancellationToken | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | A cancellation token used to stop the subscription |
|  | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') |  |


<a name="KubeMQ-Contract-Interfaces-Connections-IRPCQueryConnection-"></a>
## IRPCQueryConnection `type`

##### Namespace

KubeMQ.Contract.Interfaces.Connections

##### Summary

Houses a RPC connection to a KubeMQ host and is used to Send and Recieve messages

<a name="KubeMQ-Contract-Interfaces-Connections-IRPCQueryConnection-0"></a>
### SendRPCQuery``2(message,channel,tagCollection,timeout,cancellationToken,) `method`

##### Summary

Called to send a Message in RPC style where a response is expected

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:``0](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:``0 'T:``0') | The message being sent |
| channel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| tagCollection | [T:System.Collections.Generic.Dictionary{System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary{System.String 'T:System.Collections.Generic.Dictionary{System.String') | A set of key value pairs to me transmitted as headers attached to the message |
| timeout | [T:System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String} 'T:System.String}') | The number of milliseconds to wait for a response (default 5000 unless specified on the class) |
| cancellationToken | [T:System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{System.Int32} 'T:System.Nullable{System.Int32}') | A cancellation token to allow for cancelling the tranmission |
|  | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') |  |


<a name="KubeMQ-Contract-Interfaces-Connections-IRPCQueryConnection-1"></a>
### SubscribeRPCQuery``2(processMessage,errorRecieved,channel,group,cancellationToken,) `method`

##### Summary

Called to create a subscription to a RPC style Event channel

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| processMessage | [T:System.Func{KubeMQ.Contract.Interfaces.Messages.IMessage{``0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func{KubeMQ.Contract.Interfaces.Messages.IMessage{``0} 'T:System.Func{KubeMQ.Contract.Interfaces.Messages.IMessage{``0}') | The callback to be called when a message is recieved and a response is needed |
| errorRecieved | [T:System.Threading.Tasks.Task{KubeMQ.Contract.TaggedResponse{``1}}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task{KubeMQ.Contract.TaggedResponse{``1}}} 'T:System.Threading.Tasks.Task{KubeMQ.Contract.TaggedResponse{``1}}}') | The callback to be called if an error is recieved |
| channel | [T:System.Action{System.Exception}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action{System.Exception} 'T:System.Action{System.Exception}') | The name of the channel to transmit into.  If this is not specified here, a MessageChannel attribute is expected on T |
| group | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of a group to be subscribed as, this is used if there is more than one instance of a listener (multiple pods).  The messages will be round robined inside each group. |
| cancellationToken | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | A cancellation token used to stop the subscription |
|  | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') |  |