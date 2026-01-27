---
title: aasdk::channel::mediasource::IMediaSourceService

---

# aasdk::channel::mediasource::IMediaSourceService






`#include <IMediaSourceService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::mediasource::MediaSourceService](/Classes/d1/d39/classaasdk_1_1channel_1_1mediasource_1_1MediaSourceService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMediaSourceService](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md) > | **[Pointer](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IMediaSourceService](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md#function-imediasourceservice)**() =default |
| virtual | **[~IMediaSourceService](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md#function-~imediasourceservice)**() =default |
| virtual void | **[receive](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md#function-receive)**([IMediaSourceServiceEventHandler::Pointer](/Classes/d3/d98/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendChannelSetupResponse](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md#function-sendchannelsetupresponse)**(const aap_protobuf::service::media::shared::message::Config & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendMediaSourceWithTimestampIndication](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md#function-sendmediasourcewithtimestampindication)**([messenger::Timestamp::ValueType](/Classes/dd/dc8/classaasdk_1_1messenger_1_1Timestamp.md#typedef-valuetype) , const [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & data, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendMicrophoneOpenResponse](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md#function-sendmicrophoneopenresponse)**(const aap_protobuf::service::media::source::message::MicrophoneResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<IMediaSourceService> aasdk::channel::mediasource::IMediaSourceService::Pointer;
```


## Public Functions Documentation

### function IMediaSourceService

```cpp
IMediaSourceService() =default
```


### function ~IMediaSourceService

```cpp
virtual ~IMediaSourceService() =default
```


### function receive

```cpp
virtual void receive(
    IMediaSourceServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::mediasource::MediaSourceService::receive](/Classes/d1/d39/classaasdk_1_1channel_1_1mediasource_1_1MediaSourceService.md#function-receive)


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


### function sendMediaSourceWithTimestampIndication

```cpp
virtual void sendMediaSourceWithTimestampIndication(
    messenger::Timestamp::ValueType ,
    const common::Data & data,
    SendPromise::Pointer promise
) =0
```


### function sendMicrophoneOpenResponse

```cpp
virtual void sendMicrophoneOpenResponse(
    const aap_protobuf::service::media::source::message::MicrophoneResponse & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000