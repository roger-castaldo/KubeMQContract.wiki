## Contents
- [Decrypt(stream,headers)](#KubeMQ-Contract-Interfaces-IGlobalMessageEncryptor-0 'KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor.Decrypt(stream,headers)')
- [Encrypt(data,headers,)](#KubeMQ-Contract-Interfaces-IGlobalMessageEncryptor-1 'KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor.Encrypt(data,headers,)')

<a name="KubeMQ-Contract-Interfaces-IGlobalMessageEncryptor-"></a>
## IGlobalMessageEncryptor `type`

##### Namespace

KubeMQ.Contract.Interfaces

##### Summary

An implementation of this is used to encrypt/decrypt message bodies when 
            specified for a connection.  This is to allow for extended message security
            if desired.

<a name="KubeMQ-Contract-Interfaces-IGlobalMessageEncryptor-0"></a>
### Decrypt(stream,headers) `method`

##### Summary

Called to decrypt the message body stream recieved as a message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [T:System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'T:System.IO.Stream') | The stream representing the message body binary data |
| headers | [T:KubeMQ.Contract.Interfaces.Messages.IMessageHeader](#KubeMQ-Contract-Interfaces-Messages-IMessageHeader- 'T:KubeMQ.Contract.Interfaces.Messages.IMessageHeader') | The message headers that were provided by the message |


<a name="KubeMQ-Contract-Interfaces-IGlobalMessageEncryptor-1"></a>
### Encrypt(data,headers,) `method`

##### Summary

Called to encrypt the message body prior to transmitting a message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [T:System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'T:System.Byte[]') | The original unencrypted body data |
| headers | [T:System.Collections.Generic.Dictionary{System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary{System.String 'T:System.Collections.Generic.Dictionary{System.String') | The headers that are desired to attache to the message if needed |
|  | [T:System.String}@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String}@ 'T:System.String}@') |  |


