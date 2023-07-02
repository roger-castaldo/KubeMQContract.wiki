## Contents
- [MessageReadStyle](#KubeMQ-Contract-MessageReadStyle- 'KubeMQ.Contract.MessageReadStyle')
  - [StartNewOnly](#KubeMQ-Contract-MessageReadStyle-0 'KubeMQ.Contract.MessageReadStyle.StartNewOnly')
  - [StartFromFirst](#KubeMQ-Contract-MessageReadStyle-1 'KubeMQ.Contract.MessageReadStyle.StartFromFirst')
  - [StartFromLast](#KubeMQ-Contract-MessageReadStyle-2 'KubeMQ.Contract.MessageReadStyle.StartFromLast')
  - [StartAtSequence](#KubeMQ-Contract-MessageReadStyle-3 'KubeMQ.Contract.MessageReadStyle.StartAtSequence')
  - [StartAtTime](#KubeMQ-Contract-MessageReadStyle-4 'KubeMQ.Contract.MessageReadStyle.StartAtTime')
  - [StartAtTimeDelta](#KubeMQ-Contract-MessageReadStyle-5 'KubeMQ.Contract.MessageReadStyle.StartAtTimeDelta')

<a name="KubeMQ-Contract-MessageReadStyle-"></a>
## MessageReadStyle `type`

##### Namespace

KubeMQ.Contract

##### Summary

These are the different read styles to use when subscribing to a stored Event PubSub

<a name="KubeMQ-Contract-MessageReadStyle-0"></a>
### StartNewOnly `constants`

##### Summary

Start from the new ones (unread ones) only

<a name="KubeMQ-Contract-MessageReadStyle-1"></a>
### StartFromFirst `constants`

##### Summary

Start at the beginning

<a name="KubeMQ-Contract-MessageReadStyle-2"></a>
### StartFromLast `constants`

##### Summary

Start at the last message

<a name="KubeMQ-Contract-MessageReadStyle-3"></a>
### StartAtSequence `constants`

##### Summary

Start at message number X (this value is specified when creating the listener)

<a name="KubeMQ-Contract-MessageReadStyle-4"></a>
### StartAtTime `constants`

##### Summary

Start at time X (this value is specified when creating the listener)

<a name="KubeMQ-Contract-MessageReadStyle-5"></a>
### StartAtTimeDelta `constants`

##### Summary

Start at Time Delte X (this value is specified when creating the listener)