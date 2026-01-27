---
title: aasdk::channel::mediasink::audio::channel::TelephonyAudioChannel

---

# aasdk::channel::mediasink::audio::channel::TelephonyAudioChannel






`#include <TelephonyAudioChannel.hpp>`

Inherits from [aasdk::channel::mediasink::audio::AudioMediaSinkService](/Classes/d0/daa/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1AudioMediaSinkService.md), [aasdk::channel::mediasink::audio::IAudioMediaSinkService](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md), [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md), std::enable_shared_from_this< AudioMediaSinkService >, [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TelephonyAudioChannel](/Classes/d8/df1/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1channel_1_1TelephonyAudioChannel.md#function-telephonyaudiochannel)**(boost::asio::io_service::strand & strand, [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) messenger) |

## Additional inherited members

**Public Functions inherited from [aasdk::channel::mediasink::audio::AudioMediaSinkService](/Classes/d0/daa/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1AudioMediaSinkService.md)**

|                | Name           |
| -------------- | -------------- |
| | **[AudioMediaSinkService](/Classes/d0/daa/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1AudioMediaSinkService.md#function-audiomediasinkservice)**(boost::asio::io_service::strand & strand, [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) messenger, [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId) |
| virtual void | **[receive](/Classes/d0/daa/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1AudioMediaSinkService.md#function-receive)**([IAudioMediaSinkServiceEventHandler::Pointer](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#typedef-pointer) eventHandler) override |
| void | **[sendChannelOpenResponse](/Classes/d0/daa/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1AudioMediaSinkService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendChannelSetupResponse](/Classes/d0/daa/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1AudioMediaSinkService.md#function-sendchannelsetupresponse)**(const aap_protobuf::service::media::shared::message::Config & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendMediaAckIndication](/Classes/d0/daa/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1AudioMediaSinkService.md#function-sendmediaackindication)**(const aap_protobuf::service::media::source::message::Ack & indication, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

**Protected Functions inherited from [aasdk::channel::mediasink::audio::AudioMediaSinkService](/Classes/d0/daa/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1AudioMediaSinkService.md)**

|                | Name           |
| -------------- | -------------- |
| void | **[registerMessageHandler](/Classes/d0/daa/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1AudioMediaSinkService.md#function-registermessagehandler)**(int messageId, std::function< void(const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) &, [IAudioMediaSinkServiceEventHandler::Pointer](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#typedef-pointer))> handler) |

**Public Types inherited from [aasdk::channel::mediasink::audio::IAudioMediaSinkService](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IAudioMediaSinkService](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md) > | **[Pointer](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#typedef-pointer)**  |

**Public Functions inherited from [aasdk::channel::mediasink::audio::IAudioMediaSinkService](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IAudioMediaSinkService](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#function-iaudiomediasinkservice)**() =default |
| virtual | **[~IAudioMediaSinkService](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#function-~iaudiomediasinkservice)**() =default |
| virtual void | **[receive](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#function-receive)**([IAudioMediaSinkServiceEventHandler::Pointer](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendChannelSetupResponse](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#function-sendchannelsetupresponse)**(const aap_protobuf::service::media::shared::message::Config & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendMediaAckIndication](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#function-sendmediaackindication)**(const aap_protobuf::service::media::source::message::Ack & indication, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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

### function TelephonyAudioChannel

```cpp
TelephonyAudioChannel(
    boost::asio::io_service::strand & strand,
    messenger::IMessenger::Pointer messenger
)
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000