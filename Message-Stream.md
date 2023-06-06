## Contents
- [IMessageStream](#KubeMQ-Contract-Interfaces-Messages-IMessageStream- 'KubeMQ.Contract.Interfaces.Messages.IMessageStream')
  - [Length](#KubeMQ-Contract-Interfaces-Messages-IMessageStream-0 'KubeMQ.Contract.Interfaces.Messages.IMessageStream.Length')
  - [Stats](#KubeMQ-Contract-Interfaces-Messages-IMessageStream-1 'KubeMQ.Contract.Interfaces.Messages.IMessageStream.Stats')
- [IReadonlyMessageStream`1](#KubeMQ-Contract-Interfaces-Messages-IReadonlyMessageStream`1- 'KubeMQ.Contract.Interfaces.Messages.IReadonlyMessageStream`1')
- [IResultMessage`1](#KubeMQ-Contract-Interfaces-Messages-IResultMessage`1- 'KubeMQ.Contract.Interfaces.Messages.IResultMessage`1')
  - [Response](#KubeMQ-Contract-Interfaces-Messages-IResultMessage`1-0 'KubeMQ.Contract.Interfaces.Messages.IResultMessage`1.Response')
- [IStreamStats](#KubeMQ-Contract-Interfaces-Messages-IStreamStats- 'KubeMQ.Contract.Interfaces.Messages.IStreamStats')
  - [Errors](#KubeMQ-Contract-Interfaces-Messages-IStreamStats-0 'KubeMQ.Contract.Interfaces.Messages.IStreamStats.Errors')
  - [Success](#KubeMQ-Contract-Interfaces-Messages-IStreamStats-1 'KubeMQ.Contract.Interfaces.Messages.IStreamStats.Success')
- [IWritableMessageStream`1](#KubeMQ-Contract-Interfaces-Messages-IWritableMessageStream`1- 'KubeMQ.Contract.Interfaces.Messages.IWritableMessageStream`1')
  - [Write(message,cancellationToken,tagCollection,)](#KubeMQ-Contract-Interfaces-Messages-IWritableMessageStream`1-0 'KubeMQ.Contract.Interfaces.Messages.IWritableMessageStream`1.Write(message,cancellationToken,tagCollection,)')

<a name="KubeMQ-Contract-Interfaces-Messages-IMessageStream-"></a>
## IMessageStream `type`

##### Namespace

KubeMQ.Contract.Interfaces.Messages

##### Summary

Houses the common attributes that exist within both a ReadOnly and Writeable stream

<a name="KubeMQ-Contract-Interfaces-Messages-IMessageStream-0"></a>
### Length `property`

##### Summary

The total number of messages sent/recieved

<a name="KubeMQ-Contract-Interfaces-Messages-IMessageStream-1"></a>
### Stats `property`

##### Summary

The current statistics for the stream

<a name="KubeMQ-Contract-Interfaces-Messages-IReadonlyMessageStream`1-"></a>
## IReadonlyMessageStream`1 `type`

##### Namespace

KubeMQ.Contract.Interfaces.Messages

##### Summary

A readonly message stream implemented as an Asynchronous Enumerable for the messages coming in from a subscription

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
|  | ---- |  |


<a name="KubeMQ-Contract-Interfaces-Messages-IResultMessage`1-"></a>
## IResultMessage`1 `type`

##### Namespace

KubeMQ.Contract.Interfaces.Messages

##### Summary

Houses a Response from an RPC call

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
|  | ---- |  |


<a name="KubeMQ-Contract-Interfaces-Messages-IResultMessage`1-0"></a>
### Response `property`

##### Summary

Houses the Response, if one is returned, from the RPC call

<a name="KubeMQ-Contract-Interfaces-Messages-IStreamStats-"></a>
## IStreamStats `type`

##### Namespace

KubeMQ.Contract.Interfaces.Messages

##### Summary

Houses the current Stream Statistics (Successes recieved/sent, Errors occured)

<a name="KubeMQ-Contract-Interfaces-Messages-IStreamStats-0"></a>
### Errors `property`

##### Summary

The total number of Errors that have occured from messages being recieved/sent

<a name="KubeMQ-Contract-Interfaces-Messages-IStreamStats-1"></a>
### Success `property`

##### Summary

The total number of Messages successfully recieved into or sent from the stream

<a name="KubeMQ-Contract-Interfaces-Messages-IWritableMessageStream`1-"></a>
## IWritableMessageStream`1 `type`

##### Namespace

KubeMQ.Contract.Interfaces.Messages

##### Summary

A Writable message Stream designed to transmit the messages of type T

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
|  | ---- |  |


<a name="KubeMQ-Contract-Interfaces-Messages-IWritableMessageStream`1-0"></a>
### Write(message,cancellationToken,tagCollection,) `method`

##### Summary

Write a message of type T to the stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:`0](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:`0 'T:`0') | The message to be transmitted |
| cancellationToken | [T:System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'T:System.Threading.CancellationToken') | A cancellation token used to cancel the step if necessary |
| tagCollection | [T:System.Collections.Generic.Dictionary{System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary{System.String 'T:System.Collections.Generic.Dictionary{System.String') | A collection of headers to transmit along if desired |
|  | [T:System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String} 'T:System.String}') |  |

