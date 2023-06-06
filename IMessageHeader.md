## Contents
- [Item](#KubeMQ-Contract-Interfaces-Messages-IMessageHeader-0 'KubeMQ.Contract.Interfaces.Messages.IMessageHeader.Item')
- [Keys](#KubeMQ-Contract-Interfaces-Messages-IMessageHeader-1 'KubeMQ.Contract.Interfaces.Messages.IMessageHeader.Keys')

<a name="KubeMQ-Contract-Interfaces-Messages-IMessageHeader-"></a>
## IMessageHeader `type`

##### Namespace

KubeMQ.Contract.Interfaces.Messages

##### Summary

Houses the headers that were supplied by the respective KubeMQ message (tags)

<a name="KubeMQ-Contract-Interfaces-Messages-IMessageHeader-0"></a>
### Item `property`

##### Summary

Called to get a value for the given key if it exists

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tagKey | [T:m(System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:m(System.String 'T:m(System.String') | The key name |


<a name="KubeMQ-Contract-Interfaces-Messages-IMessageHeader-1"></a>
### Keys `property`

##### Summary

The keys available in the header

