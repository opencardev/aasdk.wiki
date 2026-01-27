---
title: aasdk::channel::mediasource::MediaSourceService

---

# aasdk::channel::mediasource::MediaSourceService






`#include <MediaSourceService.hpp>`

Inherits from [aasdk::channel::mediasource::IMediaSourceService](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md), [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md), std::enable_shared_from_this< MediaSourceService >, [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::mediasource::audio::MicrophoneAudioChannel](/Classes/dd/dfc/classaasdk_1_1channel_1_1mediasource_1_1audio_1_1MicrophoneAudioChannel.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MediaSourceService](/Classes/d1/d39/classaasdk_1_1channel_1_1mediasource_1_1MediaSourceService.md#function-mediasourceservice)**(boost::asio::io_service::strand & strand, [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) messenger, [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId) |
| virtual void | **[receive](/Classes/d1/d39/classaasdk_1_1channel_1_1mediasource_1_1MediaSourceService.md#function-receive)**([IMediaSourceServiceEventHandler::Pointer](/Classes/d3/d98/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceServiceEventHandler.md#typedef-pointer) eventHandler) override |
| void | **[sendChannelOpenResponse](/Classes/d1/d39/classaasdk_1_1channel_1_1mediasource_1_1MediaSourceService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendChannelSetupResponse](/Classes/d1/d39/classaasdk_1_1channel_1_1mediasource_1_1MediaSourceService.md#function-sendchannelsetupresponse)**(const aap_protobuf::service::media::shared::message::Config & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendMicrophoneOpenResponse](/Classes/d1/d39/classaasdk_1_1channel_1_1mediasource_1_1MediaSourceService.md#function-sendmicrophoneopenresponse)**(const aap_protobuf::service::media::source::message::MicrophoneResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendMediaSourceWithTimestampIndication](/Classes/d1/d39/classaasdk_1_1channel_1_1mediasource_1_1MediaSourceService.md#function-sendmediasourcewithtimestampindication)**([messenger::Timestamp::ValueType](/Classes/dd/dc8/classaasdk_1_1messenger_1_1Timestamp.md#typedef-valuetype) timestamp, const [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & data, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

## Additional inherited members

**Public Types inherited from [aasdk::channel::mediasource::IMediaSourceService](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMediaSourceService](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md) > | **[Pointer](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md#typedef-pointer)**  |

**Public Functions inherited from [aasdk::channel::mediasource::IMediaSourceService](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IMediaSourceService](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md#function-imediasourceservice)**() =default |
| virtual | **[~IMediaSourceService](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md#function-~imediasourceservice)**() =default |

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

### function MediaSourceService

```cpp
MediaSourceService(
    boost::asio::io_service::strand & strand,
    messenger::IMessenger::Pointer messenger,
    messenger::ChannelId channelId
)
```


### function receive

```cpp
virtual void receive(
    IMediaSourceServiceEventHandler::Pointer eventHandler
) override
```


**Reimplements**: [aasdk::channel::mediasource::IMediaSourceService::receive](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md#function-receive)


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


### function sendMicrophoneOpenResponse

```cpp
void sendMicrophoneOpenResponse(
    const aap_protobuf::service::media::source::message::MicrophoneResponse & response,
    SendPromise::Pointer promise
) override
```


### function sendMediaSourceWithTimestampIndication

```cpp
void sendMediaSourceWithTimestampIndication(
    messenger::Timestamp::ValueType timestamp,
    const common::Data & data,
    SendPromise::Pointer promise
) override
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000