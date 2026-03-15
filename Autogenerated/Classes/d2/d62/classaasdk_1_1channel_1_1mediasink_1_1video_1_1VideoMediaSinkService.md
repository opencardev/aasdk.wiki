---
title: aasdk::channel::mediasink::video::VideoMediaSinkService

---

# aasdk::channel::mediasink::video::VideoMediaSinkService






`#include <VideoMediaSinkService.hpp>`

Inherits from [aasdk::channel::mediasink::video::IVideoMediaSinkService](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md), [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md), std::enable_shared_from_this< VideoMediaSinkService >, [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::mediasink::video::channel::VideoChannel](/Classes/dd/d5a/classaasdk_1_1channel_1_1mediasink_1_1video_1_1channel_1_1VideoChannel.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[VideoMediaSinkService](/Classes/d2/d62/classaasdk_1_1channel_1_1mediasink_1_1video_1_1VideoMediaSinkService.md#function-videomediasinkservice)**(boost::asio::io_service::strand & strand, [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) messenger, [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId) |
| virtual void | **[receive](/Classes/d2/d62/classaasdk_1_1channel_1_1mediasink_1_1video_1_1VideoMediaSinkService.md#function-receive)**([IVideoMediaSinkServiceEventHandler::Pointer](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#typedef-pointer) eventHandler) override |
| void | **[sendChannelOpenResponse](/Classes/d2/d62/classaasdk_1_1channel_1_1mediasink_1_1video_1_1VideoMediaSinkService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendChannelSetupResponse](/Classes/d2/d62/classaasdk_1_1channel_1_1mediasink_1_1video_1_1VideoMediaSinkService.md#function-sendchannelsetupresponse)**(const aap_protobuf::service::media::shared::message::Config & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendMediaAckIndication](/Classes/d2/d62/classaasdk_1_1channel_1_1mediasink_1_1video_1_1VideoMediaSinkService.md#function-sendmediaackindication)**(const aap_protobuf::service::media::source::message::Ack & indication, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendVideoFocusIndication](/Classes/d2/d62/classaasdk_1_1channel_1_1mediasink_1_1video_1_1VideoMediaSinkService.md#function-sendvideofocusindication)**(const aap_protobuf::service::media::video::message::VideoFocusNotification & indication, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[registerMessageHandler](/Classes/d2/d62/classaasdk_1_1channel_1_1mediasink_1_1video_1_1VideoMediaSinkService.md#function-registermessagehandler)**(int messageId, std::function< void(const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) &, [IVideoMediaSinkServiceEventHandler::Pointer](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#typedef-pointer))> handler) |

## Additional inherited members

**Public Types inherited from [aasdk::channel::mediasink::video::IVideoMediaSinkService](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IVideoMediaSinkService](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md) > | **[Pointer](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md#typedef-pointer)**  |

**Public Functions inherited from [aasdk::channel::mediasink::video::IVideoMediaSinkService](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IVideoMediaSinkService](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md#function-ivideomediasinkservice)**() =default |
| virtual | **[~IVideoMediaSinkService](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md#function-~ivideomediasinkservice)**() =default |

**Public Functions inherited from [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md)**

|                | Name           |
| -------------- | -------------- |
| | **[Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-channel)**(boost::asio::io_service::strand & strand, [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) messenger, [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId) |
| virtual | **[~Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-~channel)**() =default |
| virtual [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[getId](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-getid)**() const override<br>Get the unique channel identifier (0-7).  |
| void | **[send](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-send)**([messenger::Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

**Protected Attributes inherited from [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md)**

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service::strand & | **[strand_](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#variable-strand-)**  |
| [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) | **[messenger_](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#variable-messenger-)**  |
| [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[channelId_](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#variable-channelid-)**  |

**Public Functions inherited from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-ichannel)**() =default |
| virtual | **[~IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-~ichannel)**() =default |
| virtual [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[getId](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-getid)**() const =0<br>Get the unique channel identifier (0-7).  |
| virtual void | **[send](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-send)**([messenger::Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0<br>Asynchronously send a message on this channel.  |


## Public Functions Documentation

### function VideoMediaSinkService

```cpp
VideoMediaSinkService(
    boost::asio::io_service::strand & strand,
    messenger::IMessenger::Pointer messenger,
    messenger::ChannelId channelId
)
```


### function receive

```cpp
virtual void receive(
    IVideoMediaSinkServiceEventHandler::Pointer eventHandler
) override
```


**Reimplements**: [aasdk::channel::mediasink::video::IVideoMediaSinkService::receive](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md#function-receive)


### function sendChannelOpenResponse

```cpp
void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) override
```


### function sendChannelSetupResponse

```cpp
void sendChannelSetupResponse(
    const aap_protobuf::service::media::shared::message::Config & response,
    SendPromise::Pointer promise
) override
```


### function sendMediaAckIndication

```cpp
void sendMediaAckIndication(
    const aap_protobuf::service::media::source::message::Ack & indication,
    SendPromise::Pointer promise
) override
```


### function sendVideoFocusIndication

```cpp
void sendVideoFocusIndication(
    const aap_protobuf::service::media::video::message::VideoFocusNotification & indication,
    SendPromise::Pointer promise
) override
```


## Protected Functions Documentation

### function registerMessageHandler

```cpp
void registerMessageHandler(
    int messageId,
    std::function< void(const common::DataConstBuffer &, IVideoMediaSinkServiceEventHandler::Pointer)> handler
)
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000