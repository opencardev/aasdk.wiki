---
title: aasdk::channel::phonestatus::IPhoneStatusService

---

# aasdk::channel::phonestatus::IPhoneStatusService






`#include <IPhoneStatusService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::phonestatus::PhoneStatusService](/Classes/d0/df5/classaasdk_1_1channel_1_1phonestatus_1_1PhoneStatusService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IPhoneStatusService](/Classes/d0/d43/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusService.md) > | **[Pointer](/Classes/d0/d43/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IPhoneStatusService](/Classes/d0/d43/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusService.md#function-iphonestatusservice)**() =default |
| virtual | **[~IPhoneStatusService](/Classes/d0/d43/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusService.md#function-~iphonestatusservice)**() =default |
| virtual void | **[receive](/Classes/d0/d43/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusService.md#function-receive)**([IPhoneStatusServiceEventHandler::Pointer](/Classes/dd/d0d/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/d0/d43/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<IPhoneStatusService> aasdk::channel::phonestatus::IPhoneStatusService::Pointer;
```


## Public Functions Documentation

### function IPhoneStatusService

```cpp
IPhoneStatusService() =default
```


### function ~IPhoneStatusService

```cpp
virtual ~IPhoneStatusService() =default
```


### function receive

```cpp
virtual void receive(
    IPhoneStatusServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::phonestatus::PhoneStatusService::receive](/Classes/d0/df5/classaasdk_1_1channel_1_1phonestatus_1_1PhoneStatusService.md#function-receive)


### function sendChannelOpenResponse

```cpp
virtual void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000