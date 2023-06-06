## Contents
- [ID](#KubeMQ-Contract-Interfaces-Messages-IMessageQueue`1-0 'KubeMQ.Contract.Interfaces.Messages.IMessageQueue`1.ID')
- [HasMore](#KubeMQ-Contract-Interfaces-Messages-IMessageQueue`1-1 'KubeMQ.Contract.Interfaces.Messages.IMessageQueue`1.HasMore')
- [Peek](#KubeMQ-Contract-Interfaces-Messages-IMessageQueue`1-2 'KubeMQ.Contract.Interfaces.Messages.IMessageQueue`1.Peek')
- [Pop](#KubeMQ-Contract-Interfaces-Messages-IMessageQueue`1-3 'KubeMQ.Contract.Interfaces.Messages.IMessageQueue`1.Pop')
- [Pop(count)](#KubeMQ-Contract-Interfaces-Messages-IMessageQueue`1-4 'KubeMQ.Contract.Interfaces.Messages.IMessageQueue`1.Pop(count)')


<a name="KubeMQ-Contract-Interfaces-Messages-IMessageQueue`1-"></a>
## IMessageQueue`1 `type`

##### Namespace

KubeMQ.Contract.Interfaces.Messages

##### Summary

Represents a Message Queue on the KubeMQ server of type T

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
|  | ---- |  |


<a name="KubeMQ-Contract-Interfaces-Messages-IMessageQueue`1-0"></a>
### ID `property`

##### Summary

A unique ID representing the queue

<a name="KubeMQ-Contract-Interfaces-Messages-IMessageQueue`1-1"></a>
### HasMore `property`

##### Summary

Returns true if there are any more messages in the queue

<a name="KubeMQ-Contract-Interfaces-Messages-IMessageQueue`1-2"></a>
### Peek `method`

##### Summary

Called to peek a message from the queue (this will not remove the message from the queue)

<a name="KubeMQ-Contract-Interfaces-Messages-IMessageQueue`1-3"></a>
### Pop `method`

##### Summary

Called to pop a message from the queue (this WILL remove the message from the queue)

<a name="KubeMQ-Contract-Interfaces-Messages-IMessageQueue`1-4"></a>
### Pop(count) `method`

##### Summary

Called to pop at least {count} messages from the queue (this WILL remove the messages returned from the queue)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| count | [T:System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'T:System.Int32') | The number of messages to pop from the queue |

