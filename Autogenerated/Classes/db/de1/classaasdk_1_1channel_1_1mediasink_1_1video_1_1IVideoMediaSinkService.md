---
title: aasdk::channel::mediasink::video::IVideoMediaSinkService

---

# aasdk::channel::mediasink::video::IVideoMediaSinkService






`#include <IVideoMediaSinkService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::mediasink::video::VideoMediaSinkService](/Classes/d2/d62/classaasdk_1_1channel_1_1mediasink_1_1video_1_1VideoMediaSinkService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IVideoMediaSinkService](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md) > | **[Pointer](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IVideoMediaSinkService](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md#function-ivideomediasinkservice)**() =default |
| virtual | **[~IVideoMediaSinkService](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md#function-~ivideomediasinkservice)**() =default |
| virtual void | **[receive](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md#function-receive)**([IVideoMediaSinkServiceEventHandler::Pointer](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendChannelSetupResponse](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md#function-sendchannelsetupresponse)**(const aap_protobuf::service::media::shared::message::Config & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendMediaAckIndication](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md#function-sendmediaackindication)**(const aap_protobuf::service::media::source::message::Ack & indication, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendVideoFocusIndication](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md#function-sendvideofocusindication)**(const aap_protobuf::service::media::video::message::VideoFocusNotification & indication, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<IVideoMediaSinkService> aasdk::channel::mediasink::video::IVideoMediaSinkService::Pointer;
```


## Public Functions Documentation

### function IVideoMediaSinkService

```cpp
IVideoMediaSinkService() =default
```


### function ~IVideoMediaSinkService

```cpp
virtual ~IVideoMediaSinkService() =default
```


### function receive

```cpp
virtual void receive(
    IVideoMediaSinkServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::mediasink::video::VideoMediaSinkService::receive](/Classes/d2/d62/classaasdk_1_1channel_1_1mediasink_1_1video_1_1VideoMediaSinkService.md#function-receive)


### function sendChannelOpenResponse

```cpp
virtual void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) =0
```


### function sendChannelSetupResponse

```cpp
virtual void sendChannelSetupResponse(
    const aap_protobuf::service::media::shared::message::Config & response,
    SendPromise::Pointer promise
) =0
```


### function sendMediaAckIndication

```cpp
virtual void sendMediaAckIndication(
    const aap_protobuf::service::media::source::message::Ack & indication,
    SendPromise::Pointer promise
) =0
```


### function sendVideoFocusIndication

```cpp
virtual void sendVideoFocusIndication(
    const aap_protobuf::service::media::video::message::VideoFocusNotification & indication,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000