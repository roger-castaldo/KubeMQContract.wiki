## Contents
- [MessageChannel](#KubeMQ-Contract-Attributes-MessageChannel- 'KubeMQ.Contract.Attributes.MessageChannel')
  - [#ctor(name)](#KubeMQ-Contract-Attributes-MessageChannel-0 'KubeMQ.Contract.Attributes.MessageChannel.#ctor(name)')
- [MessageName](#KubeMQ-Contract-Attributes-MessageName- 'KubeMQ.Contract.Attributes.MessageName')
  - [#ctor(value)](#KubeMQ-Contract-Attributes-MessageName-0 'KubeMQ.Contract.Attributes.MessageName.#ctor(value)')
- [MessageQueuePolicy](#KubeMQ-Contract-Attributes-MessageQueuePolicy- 'KubeMQ.Contract.Attributes.MessageQueuePolicy')
  - [#ctor(expirationSeconds,maxCount,maxCountChannel)](#KubeMQ-Contract-Attributes-MessageQueuePolicy-0 'KubeMQ.Contract.Attributes.MessageQueuePolicy.#ctor(expirationSeconds,maxCount,maxCountChannel)')
- [MessageResponseTimeout](#KubeMQ-Contract-Attributes-MessageResponseTimeout- 'KubeMQ.Contract.Attributes.MessageResponseTimeout')
  - [#ctor(value)](#KubeMQ-Contract-Attributes-MessageResponseTimeout-0 'KubeMQ.Contract.Attributes.MessageResponseTimeout.#ctor(value)')
- [MessageVersion](#KubeMQ-Contract-Attributes-MessageVersion- 'KubeMQ.Contract.Attributes.MessageVersion')
  - [#ctor(version)](#KubeMQ-Contract-Attributes-MessageVersion-0 'KubeMQ.Contract.Attributes.MessageVersion.#ctor(version)')
- [RPCCommandType](#KubeMQ-Contract-Attributes-RPCCommandType- 'KubeMQ.Contract.Attributes.RPCCommandType')
  - [#ctor(type)](#KubeMQ-Contract-Attributes-RPCCommandType-0 'KubeMQ.Contract.Attributes.RPCCommandType.#ctor(type)')
- [StoredMessage](#KubeMQ-Contract-Attributes-StoredMessage- 'KubeMQ.Contract.Attributes.StoredMessage')
  - [#ctor(style)](#KubeMQ-Contract-Attributes-StoredMessage-0 'KubeMQ.Contract.Attributes.StoredMessage.#ctor(style)')

<a name="KubeMQ-Contract-Attributes-MessageChannel-"></a>
## MessageChannel `type`

##### Namespace

KubeMQ.Contract.Attributes

##### Summary

Use this attribute to specify the Channel name used for transmitting this message class.
            This can be overidden by specifying the channel on the method calls, but a value must 
            be specified, either using the attribute or by specifying in the input.

<a name="KubeMQ-Contract-Attributes-MessageChannel-0"></a>
### #ctor(name) `constructor`

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name of the Channel to be used for transmitting this message class. |


<a name="KubeMQ-Contract-Attributes-MessageName-"></a>
## MessageName `type`

##### Namespace

KubeMQ.Contract.Attributes

##### Summary

Used to specify the name of the message type inside the system.  
            Default is to use the class name, however, this can be used to 
            override that and allow for different versions of a message to 
            have the same name withing the tranmission system.

<a name="KubeMQ-Contract-Attributes-MessageName-0"></a>
### #ctor(value) `constructor`

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The name to use for the class when transmitting |


<a name="KubeMQ-Contract-Attributes-MessageQueuePolicy-"></a>
## MessageQueuePolicy `type`

##### Namespace

KubeMQ.Contract.Attributes

##### Summary

Used to define the Queue policy (settings) for a class when 
            using the Queue capabilities of KubeMQ.  All these values can
            be overidden at the call to Enqueue a message.

<a name="KubeMQ-Contract-Attributes-MessageQueuePolicy-0"></a>
### #ctor(expirationSeconds,maxCount,maxCountChannel) `constructor`

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| expirationSeconds | [T:System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{System.Int32} 'T:System.Nullable{System.Int32}') | The number of seconds a message can exist in the queue before being expired |
| maxCount | [T:System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable{System.Int32} 'T:System.Nullable{System.Int32}') | The maximum number of messages allowed in the queue |
| maxCountChannel | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The channel to transfer messages to when the queue is full |


<a name="KubeMQ-Contract-Attributes-MessageResponseTimeout-"></a>
## MessageResponseTimeout `type`

##### Namespace

KubeMQ.Contract.Attributes

##### Summary

Use this attribute to specify the timeout (in milliseconds) for a response 
            from an RPC call for the specific class that this is attached to.  This can 
            be overridden by supplying a timeout value when making an RPC call.

<a name="KubeMQ-Contract-Attributes-MessageResponseTimeout-0"></a>
### #ctor(value) `constructor`

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [T:System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'T:System.Int32') | The number of milliseconds for an RPC call response to return |


<a name="KubeMQ-Contract-Attributes-MessageVersion-"></a>
## MessageVersion `type`

##### Namespace

KubeMQ.Contract.Attributes

##### Summary

Used to tag the version number of a specific message class.
            By default all messages are tagged as version 0.0.0.0.
            By using this tag, combined with the MessageName you can create multiple
            versions of the same message and if you create converters for those versions
            it allows you to not necessarily update code for call handling immediately.

<a name="KubeMQ-Contract-Attributes-MessageVersion-0"></a>
### #ctor(version) `constructor`

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| version | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The version number to tag this message class during transmission |


<a name="KubeMQ-Contract-Attributes-RPCCommandType-"></a>
## RPCCommandType `type`

##### Namespace

KubeMQ.Contract.Attributes

##### Summary

Use this attribute to specify which type of RPC call is being made with this message.
            The value can be overridden at the RPC call, but there must be an RPCType specified.

<a name="KubeMQ-Contract-Attributes-RPCCommandType-0"></a>
### #ctor(type) `constructor`

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [T:KubeMQ.Contract.RPCType](#KubeMQ-Contract-RPCType- 'T:KubeMQ.Contract.RPCType') | The type of RPC call that this class represents |


<a name="KubeMQ-Contract-Attributes-StoredMessage-"></a>
## StoredMessage `type`

##### Namespace

KubeMQ.Contract.Attributes

##### Summary

Use this attribute to specify Event Storage 
            as well as the reading style from the Event Storage.

<a name="KubeMQ-Contract-Attributes-StoredMessage-0"></a>
### #ctor(style) `constructor`

##### Summary



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| style | [T:KubeMQ.Contract.MessageReadStyle](#KubeMQ-Contract-MessageReadStyle- 'T:KubeMQ.Contract.MessageReadStyle') | The desired Read Style to use when using a listener |


