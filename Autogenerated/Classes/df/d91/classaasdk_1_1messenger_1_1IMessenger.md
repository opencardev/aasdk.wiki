---
title: aasdk::messenger::IMessenger

---

# aasdk::messenger::IMessenger






`#include <IMessenger.hpp>`

Inherited by [aasdk::messenger::Messenger](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMessenger](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md) > | **[Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IMessenger](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#function-imessenger)**() =default |
| virtual | **[~IMessenger](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#function-~imessenger)**() =default |
| virtual void | **[enqueueReceive](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#function-enqueuereceive)**([ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId, [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[enqueueSend](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#function-enqueuesend)**([Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[stop](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#function-stop)**() =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IMessenger> aasdk::messenger::IMessenger::Pointer;
```


## Public Functions Documentation

### function IMessenger

```cpp
IMessenger() =default
```


### function ~IMessenger

```cpp
virtual ~IMessenger() =default
```


### function enqueueReceive

```cpp
virtual void enqueueReceive(
    ChannelId channelId,
    ReceivePromise::Pointer promise
) =0
```


**Reimplemented by**: [aasdk::messenger::Messenger::enqueueReceive](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md#function-enqueuereceive)


### function enqueueSend

```cpp
virtual void enqueueSend(
    Message::Pointer message,
    SendPromise::Pointer promise
) =0
```


### function stop

```cpp
virtual void stop() =0
```


**Reimplemented by**: [aasdk::messenger::Messenger::stop](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md#function-stop)


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000