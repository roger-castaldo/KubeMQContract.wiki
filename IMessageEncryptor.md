## Contents
- [Decrypt(stream,headers)](#KubeMQ-Contract-Interfaces-Messages-IMessageEncryptor`1-0 'KubeMQ.Contract.Interfaces.Messages.IMessageEncryptor`1.Decrypt(stream,headers)')
- [Encrypt(data,headers,)](#KubeMQ-Contract-Interfaces-Messages-IMessageEncryptor`1-1 'KubeMQ.Contract.Interfaces.Messages.IMessageEncryptor`1.Encrypt(data,headers,)')

<a name="KubeMQ-Contract-Interfaces-Messages-IMessageEncryptor`1-"></a>
## IMessageEncryptor`1 `type`

##### Namespace

KubeMQ.Contract.Interfaces.Messages

##### Summary

Used to define a specific message encryptor for the type T.  
            This will override the global decryptor if specified for this connection 
            as well as the default of not encrypting the message body

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
|  | ---- |  |


<a name="KubeMQ-Contract-Interfaces-Messages-IMessageEncryptor`1-0"></a>
### Decrypt(stream,headers) `method`

##### Summary

Called to Decrypt the byte stream provided by the KubeMQ message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [T:System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'T:System.IO.Stream') | The byte stream from the message body |
| headers | [T:KubeMQ.Contract.Interfaces.Messages.IMessageHeader](#KubeMQ-Contract-Interfaces-Messages-IMessageHeader- 'T:KubeMQ.Contract.Interfaces.Messages.IMessageHeader') | The headers from the message |


<a name="KubeMQ-Contract-Interfaces-Messages-IMessageEncryptor`1-1"></a>
### Encrypt(data,headers,) `method`

##### Summary

Called to Encrypt the byte array of the message after being encoded

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [T:System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'T:System.Byte[]') | The byte array representing the encoded message body |
| headers | [T:System.Collections.Generic.Dictionary{System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary{System.String 'T:System.Collections.Generic.Dictionary{System.String') | The headers to be attached to the message if needed |
|  | [T:System.String}@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String}@ 'T:System.String}@') |  |


