---
title: aasdk::channel::mediaplaybackstatus::IMediaPlaybackStatusService

---

# aasdk::channel::mediaplaybackstatus::IMediaPlaybackStatusService






`#include <IMediaPlaybackStatusService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::mediaplaybackstatus::MediaPlaybackStatusService](/Classes/d4/d0e/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1MediaPlaybackStatusService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMediaPlaybackStatusService](/Classes/d9/d3d/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusService.md) > | **[Pointer](/Classes/d9/d3d/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IMediaPlaybackStatusService](/Classes/d9/d3d/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusService.md#function-imediaplaybackstatusservice)**() =default |
| virtual | **[~IMediaPlaybackStatusService](/Classes/d9/d3d/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusService.md#function-~imediaplaybackstatusservice)**() =default |
| virtual void | **[receive](/Classes/d9/d3d/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusService.md#function-receive)**([IMediaPlaybackStatusServiceEventHandler::Pointer](/Classes/de/d95/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/d9/d3d/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<IMediaPlaybackStatusService> aasdk::channel::mediaplaybackstatus::IMediaPlaybackStatusService::Pointer;
```


## Public Functions Documentation

### function IMediaPlaybackStatusService

```cpp
IMediaPlaybackStatusService() =default
```


### function ~IMediaPlaybackStatusService

```cpp
virtual ~IMediaPlaybackStatusService() =default
```


### function receive

```cpp
virtual void receive(
    IMediaPlaybackStatusServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::mediaplaybackstatus::MediaPlaybackStatusService::receive](/Classes/d4/d0e/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1MediaPlaybackStatusService.md#function-receive)


### function sendChannelOpenResponse

```cpp
virtual void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000