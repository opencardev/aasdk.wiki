---
title: aasdk::channel::mediasource::IMediaSourceServiceEventHandler

---

# aasdk::channel::mediasource::IMediaSourceServiceEventHandler






`#include <IMediaSourceServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMediaSourceServiceEventHandler](/Classes/d3/d98/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceServiceEventHandler.md) > | **[Pointer](/Classes/d3/d98/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IMediaSourceServiceEventHandler](/Classes/d3/d98/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceServiceEventHandler.md#function-imediasourceserviceeventhandler)**() =default |
| virtual | **[~IMediaSourceServiceEventHandler](/Classes/d3/d98/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceServiceEventHandler.md#function-~imediasourceserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/d3/d98/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onMediaChannelSetupRequest](/Classes/d3/d98/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceServiceEventHandler.md#function-onmediachannelsetuprequest)**(const aap_protobuf::service::media::shared::message::Setup & request) =0 |
| virtual void | **[onMediaSourceOpenRequest](/Classes/d3/d98/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceServiceEventHandler.md#function-onmediasourceopenrequest)**(const aap_protobuf::service::media::source::message::MicrophoneRequest & request) =0 |
| virtual void | **[onMediaChannelAckIndication](/Classes/d3/d98/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceServiceEventHandler.md#function-onmediachannelackindication)**(const aap_protobuf::service::media::source::message::Ack & indication) =0 |
| virtual void | **[onChannelError](/Classes/d3/d98/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IMediaSourceServiceEventHandler> aasdk::channel::mediasource::IMediaSourceServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function IMediaSourceServiceEventHandler

```cpp
IMediaSourceServiceEventHandler() =default
```


### function ~IMediaSourceServiceEventHandler

```cpp
virtual ~IMediaSourceServiceEventHandler() =default
```


### function onChannelOpenRequest

```cpp
virtual void onChannelOpenRequest(
    const aap_protobuf::service::control::message::ChannelOpenRequest & request
) =0
```


### function onMediaChannelSetupRequest

```cpp
virtual void onMediaChannelSetupRequest(
    const aap_protobuf::service::media::shared::message::Setup & request
) =0
```


### function onMediaSourceOpenRequest

```cpp
virtual void onMediaSourceOpenRequest(
    const aap_protobuf::service::media::source::message::MicrophoneRequest & request
) =0
```


### function onMediaChannelAckIndication

```cpp
virtual void onMediaChannelAckIndication(
    const aap_protobuf::service::media::source::message::Ack & indication
) =0
```


### function onChannelError

```cpp
virtual void onChannelError(
    const error::Error & e
) =0
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000