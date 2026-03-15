---
title: aasdk::channel::mediasink::audio::IAudioMediaSinkService

---

# aasdk::channel::mediasink::audio::IAudioMediaSinkService






`#include <IAudioMediaSinkService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::mediasink::audio::AudioMediaSinkService](/Classes/d0/daa/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1AudioMediaSinkService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IAudioMediaSinkService](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md) > | **[Pointer](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IAudioMediaSinkService](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#function-iaudiomediasinkservice)**() =default |
| virtual | **[~IAudioMediaSinkService](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#function-~iaudiomediasinkservice)**() =default |
| virtual void | **[receive](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#function-receive)**([IAudioMediaSinkServiceEventHandler::Pointer](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendChannelSetupResponse](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#function-sendchannelsetupresponse)**(const aap_protobuf::service::media::shared::message::Config & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendMediaAckIndication](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md#function-sendmediaackindication)**(const aap_protobuf::service::media::source::message::Ack & indication, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<IAudioMediaSinkService> aasdk::channel::mediasink::audio::IAudioMediaSinkService::Pointer;
```


## Public Functions Documentation

### function IAudioMediaSinkService

```cpp
IAudioMediaSinkService() =default
```


### function ~IAudioMediaSinkService

```cpp
virtual ~IAudioMediaSinkService() =default
```


### function receive

```cpp
virtual void receive(
    IAudioMediaSinkServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::mediasink::audio::AudioMediaSinkService::receive](/Classes/d0/daa/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1AudioMediaSinkService.md#function-receive)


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


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000