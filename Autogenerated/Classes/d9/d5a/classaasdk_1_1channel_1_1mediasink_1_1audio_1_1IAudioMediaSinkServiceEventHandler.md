---
title: aasdk::channel::mediasink::audio::IAudioMediaSinkServiceEventHandler

---

# aasdk::channel::mediasink::audio::IAudioMediaSinkServiceEventHandler






`#include <IAudioMediaSinkServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IAudioMediaSinkServiceEventHandler](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md) > | **[Pointer](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IAudioMediaSinkServiceEventHandler](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#function-iaudiomediasinkserviceeventhandler)**() =default |
| virtual | **[~IAudioMediaSinkServiceEventHandler](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#function-~iaudiomediasinkserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onMediaChannelSetupRequest](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#function-onmediachannelsetuprequest)**(const aap_protobuf::service::media::shared::message::Setup & request) =0 |
| virtual void | **[onMediaChannelStartIndication](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#function-onmediachannelstartindication)**(const aap_protobuf::service::media::shared::message::Start & indication) =0 |
| virtual void | **[onMediaChannelStopIndication](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#function-onmediachannelstopindication)**(const aap_protobuf::service::media::shared::message::Stop & indication) =0 |
| virtual void | **[onMediaWithTimestampIndication](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#function-onmediawithtimestampindication)**([messenger::Timestamp::ValueType](/Classes/dd/dc8/classaasdk_1_1messenger_1_1Timestamp.md#typedef-valuetype) , const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) =0 |
| virtual void | **[onMediaIndication](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#function-onmediaindication)**(const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) =0 |
| virtual void | **[onChannelError](/Classes/d9/d5a/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IAudioMediaSinkServiceEventHandler> aasdk::channel::mediasink::audio::IAudioMediaSinkServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function IAudioMediaSinkServiceEventHandler

```cpp
IAudioMediaSinkServiceEventHandler() =default
```


### function ~IAudioMediaSinkServiceEventHandler

```cpp
virtual ~IAudioMediaSinkServiceEventHandler() =default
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


### function onMediaChannelStartIndication

```cpp
virtual void onMediaChannelStartIndication(
    const aap_protobuf::service::media::shared::message::Start & indication
) =0
```


### function onMediaChannelStopIndication

```cpp
virtual void onMediaChannelStopIndication(
    const aap_protobuf::service::media::shared::message::Stop & indication
) =0
```


### function onMediaWithTimestampIndication

```cpp
virtual void onMediaWithTimestampIndication(
    messenger::Timestamp::ValueType ,
    const common::DataConstBuffer & buffer
) =0
```


### function onMediaIndication

```cpp
virtual void onMediaIndication(
    const common::DataConstBuffer & buffer
) =0
```


### function onChannelError

```cpp
virtual void onChannelError(
    const error::Error & e
) =0
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000