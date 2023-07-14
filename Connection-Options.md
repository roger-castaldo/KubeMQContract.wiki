## Contents
- [ConnectionOptions](#KubeMQ-Contract-ConnectionOptions- 'KubeMQ.Contract.ConnectionOptions')
  - [Address](#KubeMQ-Contract-ConnectionOptions-0 'KubeMQ.Contract.ConnectionOptions.Address')
  - [ClientId](#KubeMQ-Contract-ConnectionOptions-1 'KubeMQ.Contract.ConnectionOptions.ClientId')
  - [AuthToken](#KubeMQ-Contract-ConnectionOptions-2 'KubeMQ.Contract.ConnectionOptions.AuthToken')
  - [SSLRootCertificate](#KubeMQ-Contract-ConnectionOptions-3 'KubeMQ.Contract.ConnectionOptions.SSLRootCertificate')
  - [SSLKey](#KubeMQ-Contract-ConnectionOptions-4 'KubeMQ.Contract.ConnectionOptions.SSLKey')
  - [SSLCertificate](#KubeMQ-Contract-ConnectionOptions-5 'KubeMQ.Contract.ConnectionOptions.SSLCertificate')
  - [ReconnectInterval](#KubeMQ-Contract-ConnectionOptions-6 'KubeMQ.Contract.ConnectionOptions.ReconnectInterval')
  - [MaxBodySize](#KubeMQ-Contract-ConnectionOptions-7 'KubeMQ.Contract.ConnectionOptions.MaxBodySize')
  - [Logger](#KubeMQ-Contract-ConnectionOptions-8 'KubeMQ.Contract.ConnectionOptions.Logger')
  - [EstablishConnection(globalMessageEncoder,globalMessageEncryptor)](#KubeMQ-Contract-ConnectionOptions-9 'KubeMQ.Contract.ConnectionOptions.EstablishConnection(globalMessageEncoder,globalMessageEncryptor)')
  - [EstablishPubSubConnection(globalMessageEncoder,globalMessageEncryptor)](#KubeMQ-Contract-ConnectionOptions-10 'KubeMQ.Contract.ConnectionOptions.EstablishPubSubConnection(globalMessageEncoder,globalMessageEncryptor)')
  - [EstablishPubSubStreamConnection(globalMessageEncoder,globalMessageEncryptor)](#KubeMQ-Contract-ConnectionOptions-11 'KubeMQ.Contract.ConnectionOptions.EstablishPubSubStreamConnection(globalMessageEncoder,globalMessageEncryptor)')
  - [EstablishRPCQueryConnection(globalMessageEncoder,globalMessageEncryptor)](#KubeMQ-Contract-ConnectionOptions-12 'KubeMQ.Contract.ConnectionOptions.EstablishRPCQueryConnection(globalMessageEncoder,globalMessageEncryptor)')
  - [EstablishRPCCommandConnection(globalMessageEncoder,globalMessageEncryptor)](#KubeMQ-Contract-ConnectionOptions-13 'KubeMQ.Contract.ConnectionOptions.EstablishRPCCommandConnection(globalMessageEncoder,globalMessageEncryptor)')
  - [EstablishQueueConnection(globalMessageEncoder,globalMessageEncryptor)](#KubeMQ-Contract-ConnectionOptions-14 'KubeMQ.Contract.ConnectionOptions.EstablishQueueConnection(globalMessageEncoder,globalMessageEncryptor)')


<a name="KubeMQ-Contract-ConnectionOptions-"></a>
## ConnectionOptions `type`

##### Namespace

KubeMQ.Contract

##### Summary

Houses the Connection Settings to use to connect to the particular instance of KubeMQ

<a name="KubeMQ-Contract-ConnectionOptions-0"></a>
### Address `property`

##### Summary

The address and port to connection to.  This can be the dns name or an ip address.
            Use the format {ip/name}:{portnumber}.  Typically KubeMQ is configured to listen on 
            port 50000

<a name="KubeMQ-Contract-ConnectionOptions-1"></a>
### ClientId `property`

##### Summary

The Unique Identification to be used when connecting to the KubeMQ server

<a name="KubeMQ-Contract-ConnectionOptions-2"></a>
### AuthToken `property`

##### Summary

The authentication token to use when connecting to the KubeMQ server

<a name="KubeMQ-Contract-ConnectionOptions-3"></a>
### SSLRootCertificate `property`

##### Summary

The SSL Root certificate to use when connecting to the KubeMQ server

<a name="KubeMQ-Contract-ConnectionOptions-4"></a>
### SSLKey `property`

##### Summary

The SSL Key to use when connecting to the KubeMQ server

<a name="KubeMQ-Contract-ConnectionOptions-5"></a>
### SSLCertificate `property`

##### Summary

The SSL Certificat to use when connecting to the KubeMQ server

<a name="KubeMQ-Contract-ConnectionOptions-6"></a>
### ReconnectInterval `property`

##### Summary

Milliseconds to wait in between attempted reconnects to the KubeMQ server

<a name="KubeMQ-Contract-ConnectionOptions-7"></a>
### MaxBodySize `property`

##### Summary

The maximum body size in bytes configured on the KubeMQ server, default is 4096.
            If the encoded message exceeds the size, it will zip it in an attempt to transmit the 
            message.  If it still fails in size, an exception will be thrown.

<a name="KubeMQ-Contract-ConnectionOptions-8"></a>
### Logger `property`

##### Summary

The ILoggerProvider instance to use for logging against any connections produced by these options.


<a name="KubeMQ-Contract-ConnectionOptions-9"></a>
### EstablishConnection(globalMessageEncoder,globalMessageEncryptor) `method`

##### Summary

Called to use the Current Options to establish a connection to the KubeMQ server.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| globalMessageEncoder | [T:KubeMQ.Contract.Interfaces.IGlobalMessageEncoder](#KubeMQ-Contract-Interfaces-IGlobalMessageEncoder- 'T:KubeMQ.Contract.Interfaces.IGlobalMessageEncoder') | If desired, an encoder can be specified here and will be used to encode message bodies as the default.  
            A type specific encoder can be specified to override this for that particular type of message. |
| globalMessageEncryptor | [T:KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor](#KubeMQ-Contract-Interfaces-IGlobalMessageEncryptor- 'T:KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor') | If desired, an encryptor can be specified here and will be used to secure the message bodies as the default.  
            A type specific encryptor can be specified to override this for that particular type of message. |


<a name="KubeMQ-Contract-ConnectionOptions-10"></a>
### EstablishPubSubConnection(globalMessageEncoder,globalMessageEncryptor) `method`

##### Summary

Called to use the Current Options to establish a Pub/Sub connection to the KubeMQ server.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| globalMessageEncoder | [T:KubeMQ.Contract.Interfaces.IGlobalMessageEncoder](#KubeMQ-Contract-Interfaces-IGlobalMessageEncoder- 'T:KubeMQ.Contract.Interfaces.IGlobalMessageEncoder') | If desired, an encoder can be specified here and will be used to encode message bodies as the default.  
            A type specific encoder can be specified to override this for that particular type of message. |
| globalMessageEncryptor | [T:KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor](#KubeMQ-Contract-Interfaces-IGlobalMessageEncryptor- 'T:KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor') | If desired, an encryptor can be specified here and will be used to secure the message bodies as the default.  
            A type specific encryptor can be specified to override this for that particular type of message. |


<a name="KubeMQ-Contract-ConnectionOptions-11"></a>
### EstablishPubSubStreamConnection(globalMessageEncoder,globalMessageEncryptor) `method`

##### Summary

Called to use the Current Options to establish a Pub/Sub Stream connection to the KubeMQ server.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| globalMessageEncoder | [T:KubeMQ.Contract.Interfaces.IGlobalMessageEncoder](#KubeMQ-Contract-Interfaces-IGlobalMessageEncoder- 'T:KubeMQ.Contract.Interfaces.IGlobalMessageEncoder') | If desired, an encoder can be specified here and will be used to encode message bodies as the default.  
            A type specific encoder can be specified to override this for that particular type of message. |
| globalMessageEncryptor | [T:KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor](#KubeMQ-Contract-Interfaces-IGlobalMessageEncryptor- 'T:KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor') | If desired, an encryptor can be specified here and will be used to secure the message bodies as the default.  
            A type specific encryptor can be specified to override this for that particular type of message. |


<a name="KubeMQ-Contract-ConnectionOptions-12"></a>
### EstablishRPCQueryConnection(globalMessageEncoder,globalMessageEncryptor) `method`

##### Summary

Called to use the Current Options to establish a RPC Query connection to the KubeMQ server.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| globalMessageEncoder | [T:KubeMQ.Contract.Interfaces.IGlobalMessageEncoder](#KubeMQ-Contract-Interfaces-IGlobalMessageEncoder- 'T:KubeMQ.Contract.Interfaces.IGlobalMessageEncoder') | If desired, an encoder can be specified here and will be used to encode message bodies as the default.  
            A type specific encoder can be specified to override this for that particular type of message. |
| globalMessageEncryptor | [T:KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor](#KubeMQ-Contract-Interfaces-IGlobalMessageEncryptor- 'T:KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor') | If desired, an encryptor can be specified here and will be used to secure the message bodies as the default.  
            A type specific encryptor can be specified to override this for that particular type of message. |


<a name="KubeMQ-Contract-ConnectionOptions-13"></a>
### EstablishRPCCommandConnection(globalMessageEncoder,globalMessageEncryptor) `method`

##### Summary

Called to use the Current Options to establish a RPC Command connection to the KubeMQ server.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| globalMessageEncoder | [T:KubeMQ.Contract.Interfaces.IGlobalMessageEncoder](#KubeMQ-Contract-Interfaces-IGlobalMessageEncoder- 'T:KubeMQ.Contract.Interfaces.IGlobalMessageEncoder') | If desired, an encoder can be specified here and will be used to encode message bodies as the default.  
            A type specific encoder can be specified to override this for that particular type of message. |
| globalMessageEncryptor | [T:KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor](#KubeMQ-Contract-Interfaces-IGlobalMessageEncryptor- 'T:KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor') | If desired, an encryptor can be specified here and will be used to secure the message bodies as the default.  
            A type specific encryptor can be specified to override this for that particular type of message. |


<a name="KubeMQ-Contract-ConnectionOptions-14"></a>
### EstablishQueueConnection(globalMessageEncoder,globalMessageEncryptor) `method`

##### Summary

Called to use the Current Options to establish a Queue connection to the KubeMQ server.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| globalMessageEncoder | [T:KubeMQ.Contract.Interfaces.IGlobalMessageEncoder](#KubeMQ-Contract-Interfaces-IGlobalMessageEncoder- 'T:KubeMQ.Contract.Interfaces.IGlobalMessageEncoder') | If desired, an encoder can be specified here and will be used to encode message bodies as the default.  
            A type specific encoder can be specified to override this for that particular type of message. |
| globalMessageEncryptor | [T:KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor](#KubeMQ-Contract-Interfaces-IGlobalMessageEncryptor- 'T:KubeMQ.Contract.Interfaces.IGlobalMessageEncryptor') | If desired, an encryptor can be specified here and will be used to secure the message bodies as the default.  
            A type specific encryptor can be specified to override this for that particular type of message. |