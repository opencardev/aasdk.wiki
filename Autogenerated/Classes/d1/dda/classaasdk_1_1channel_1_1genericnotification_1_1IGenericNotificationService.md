---
title: aasdk::channel::genericnotification::IGenericNotificationService

---

# aasdk::channel::genericnotification::IGenericNotificationService






`#include <IGenericNotificationService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::genericnotification::GenericNotificationService](/Classes/d7/dbf/classaasdk_1_1channel_1_1genericnotification_1_1GenericNotificationService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IGenericNotificationService](/Classes/d1/dda/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationService.md) > | **[Pointer](/Classes/d1/dda/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IGenericNotificationService](/Classes/d1/dda/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationService.md#function-igenericnotificationservice)**() =default |
| virtual | **[~IGenericNotificationService](/Classes/d1/dda/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationService.md#function-~igenericnotificationservice)**() =default |
| virtual void | **[receive](/Classes/d1/dda/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationService.md#function-receive)**([IGenericNotificationServiceEventHandler::Pointer](/Classes/d9/dee/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/d1/dda/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

## Additional inherited members

**Public Functions inherited from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-ichannel)**() =default |
| virtual | **[~IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-~ichannel)**() =default |
| virtual [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[getId](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-getid)**() const =0<br>Get the unique channel identifier (0-7).  |
| virtual void | **[send](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-send)**([messenger::Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0<br>Asynchronously send a message on this channel.  |


## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IGenericNotificationService> aasdk::channel::genericnotification::IGenericNotificationService::Pointer;
```


## Public Functions Documentation

### function IGenericNotificationService

```cpp
IGenericNotificationService() =default
```


### function ~IGenericNotificationService

```cpp
virtual ~IGenericNotificationService() =default
```


### function receive

```cpp
virtual void receive(
    IGenericNotificationServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::genericnotification::GenericNotificationService::receive](/Classes/d7/dbf/classaasdk_1_1channel_1_1genericnotification_1_1GenericNotificationService.md#function-receive)


### function sendChannelOpenResponse

```cpp
virtual void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000