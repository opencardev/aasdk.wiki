---
title: aasdk::messenger::ChannelReceiveMessageQueue

---

# aasdk::messenger::ChannelReceiveMessageQueue






`#include <ChannelReceiveMessageQueue.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[push](/Classes/d1/d04/classaasdk_1_1messenger_1_1ChannelReceiveMessageQueue.md#function-push)**([Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message) |
| [Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) | **[pop](/Classes/d1/d04/classaasdk_1_1messenger_1_1ChannelReceiveMessageQueue.md#function-pop)**([ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId) |
| bool | **[empty](/Classes/d1/d04/classaasdk_1_1messenger_1_1ChannelReceiveMessageQueue.md#function-empty)**([ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId) const |
| void | **[clear](/Classes/d1/d04/classaasdk_1_1messenger_1_1ChannelReceiveMessageQueue.md#function-clear)**() |

## Public Functions Documentation

### function push

```cpp
void push(
    Message::Pointer message
)
```


### function pop

```cpp
Message::Pointer pop(
    ChannelId channelId
)
```


### function empty

```cpp
bool empty(
    ChannelId channelId
) const
```


### function clear

```cpp
void clear()
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000