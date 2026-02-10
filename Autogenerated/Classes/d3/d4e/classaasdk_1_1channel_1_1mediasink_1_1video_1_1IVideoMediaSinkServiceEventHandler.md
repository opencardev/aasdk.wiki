---
title: aasdk::channel::mediasink::video::IVideoMediaSinkServiceEventHandler

---

# aasdk::channel::mediasink::video::IVideoMediaSinkServiceEventHandler






`#include <IVideoMediaSinkServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IVideoMediaSinkServiceEventHandler](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md) > | **[Pointer](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IVideoMediaSinkServiceEventHandler](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#function-ivideomediasinkserviceeventhandler)**() =default |
| virtual | **[~IVideoMediaSinkServiceEventHandler](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#function-~ivideomediasinkserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onMediaChannelSetupRequest](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#function-onmediachannelsetuprequest)**(const aap_protobuf::service::media::shared::message::Setup & request) =0 |
| virtual void | **[onMediaChannelStartIndication](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#function-onmediachannelstartindication)**(const aap_protobuf::service::media::shared::message::Start & indication) =0 |
| virtual void | **[onMediaChannelStopIndication](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#function-onmediachannelstopindication)**(const aap_protobuf::service::media::shared::message::Stop & indication) =0 |
| virtual void | **[onMediaWithTimestampIndication](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#function-onmediawithtimestampindication)**([messenger::Timestamp::ValueType](/Classes/dd/dc8/classaasdk_1_1messenger_1_1Timestamp.md#typedef-valuetype) , const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) =0 |
| virtual void | **[onMediaIndication](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#function-onmediaindication)**(const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) =0 |
| virtual void | **[onVideoFocusRequest](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#function-onvideofocusrequest)**(const aap_protobuf::service::media::video::message::VideoFocusRequestNotification & request) =0 |
| virtual void | **[onChannelError](/Classes/d3/d4e/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IVideoMediaSinkServiceEventHandler> aasdk::channel::mediasink::video::IVideoMediaSinkServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function IVideoMediaSinkServiceEventHandler

```cpp
IVideoMediaSinkServiceEventHandler() =default
```


### function ~IVideoMediaSinkServiceEventHandler

```cpp
virtual ~IVideoMediaSinkServiceEventHandler() =default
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


### function onVideoFocusRequest

```cpp
virtual void onVideoFocusRequest(
    const aap_protobuf::service::media::video::message::VideoFocusRequestNotification & request
) =0
```


### function onChannelError

```cpp
virtual void onChannelError(
    const error::Error & e
) =0
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000