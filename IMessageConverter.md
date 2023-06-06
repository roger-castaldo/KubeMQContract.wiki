## Contents
- [Convert(source)](#KubeMQ-Contract-Interfaces-Conversion-IMessageConverter`2-0 'KubeMQ.Contract.Interfaces.Conversion.IMessageConverter`2.Convert(source)')

<a name="KubeMQ-Contract-Interfaces-Conversion-IMessageConverter`2-"></a>
## IMessageConverter`2 `type`

##### Namespace

KubeMQ.Contract.Interfaces.Conversion

##### Summary

Used to define a message converter.  These are called upon if a 
            message is recieved on a channel of type T but it is waiting for 
            message of type V

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
|  | ---- |  |


<a name="KubeMQ-Contract-Interfaces-Conversion-IMessageConverter`2-0"></a>
### Convert(source) `method`

##### Summary

Called to convert a message from type T to type V

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [T:`0](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:`0 'T:`0') | The message to convert |
