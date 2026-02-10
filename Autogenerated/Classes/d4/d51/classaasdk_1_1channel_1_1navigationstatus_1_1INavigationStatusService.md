---
title: aasdk::channel::navigationstatus::INavigationStatusService

---

# aasdk::channel::navigationstatus::INavigationStatusService






`#include <INavigationStatusService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::navigationstatus::NavigationStatusService](/Classes/d6/d85/classaasdk_1_1channel_1_1navigationstatus_1_1NavigationStatusService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [INavigationStatusService](/Classes/d4/d51/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusService.md) > | **[Pointer](/Classes/d4/d51/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[INavigationStatusService](/Classes/d4/d51/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusService.md#function-inavigationstatusservice)**() =default |
| virtual | **[~INavigationStatusService](/Classes/d4/d51/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusService.md#function-~inavigationstatusservice)**() =default |
| virtual void | **[receive](/Classes/d4/d51/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusService.md#function-receive)**([INavigationStatusServiceEventHandler::Pointer](/Classes/d9/d0b/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/d4/d51/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<INavigationStatusService> aasdk::channel::navigationstatus::INavigationStatusService::Pointer;
```


## Public Functions Documentation

### function INavigationStatusService

```cpp
INavigationStatusService() =default
```


### function ~INavigationStatusService

```cpp
virtual ~INavigationStatusService() =default
```


### function receive

```cpp
virtual void receive(
    INavigationStatusServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::navigationstatus::NavigationStatusService::receive](/Classes/d6/d85/classaasdk_1_1channel_1_1navigationstatus_1_1NavigationStatusService.md#function-receive)


### function sendChannelOpenResponse

```cpp
virtual void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000