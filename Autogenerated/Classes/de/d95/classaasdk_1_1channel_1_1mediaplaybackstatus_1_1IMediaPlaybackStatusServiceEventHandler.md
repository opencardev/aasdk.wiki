---
title: aasdk::channel::mediaplaybackstatus::IMediaPlaybackStatusServiceEventHandler

---

# aasdk::channel::mediaplaybackstatus::IMediaPlaybackStatusServiceEventHandler






`#include <IMediaPlaybackStatusServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMediaPlaybackStatusServiceEventHandler](/Classes/de/d95/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusServiceEventHandler.md) > | **[Pointer](/Classes/de/d95/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IMediaPlaybackStatusServiceEventHandler](/Classes/de/d95/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusServiceEventHandler.md#function-imediaplaybackstatusserviceeventhandler)**() =default |
| virtual | **[~IMediaPlaybackStatusServiceEventHandler](/Classes/de/d95/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusServiceEventHandler.md#function-~imediaplaybackstatusserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/de/d95/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onChannelError](/Classes/de/d95/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |
| virtual void | **[onMetadataUpdate](/Classes/de/d95/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusServiceEventHandler.md#function-onmetadataupdate)**(const aap_protobuf::service::mediaplayback::message::MediaPlaybackMetadata & metadata) =0 |
| virtual void | **[onPlaybackUpdate](/Classes/de/d95/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusServiceEventHandler.md#function-onplaybackupdate)**(const aap_protobuf::service::mediaplayback::message::MediaPlaybackStatus & playback) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IMediaPlaybackStatusServiceEventHandler> aasdk::channel::mediaplaybackstatus::IMediaPlaybackStatusServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function IMediaPlaybackStatusServiceEventHandler

```cpp
IMediaPlaybackStatusServiceEventHandler() =default
```


### function ~IMediaPlaybackStatusServiceEventHandler

```cpp
virtual ~IMediaPlaybackStatusServiceEventHandler() =default
```


### function onChannelOpenRequest

```cpp
virtual void onChannelOpenRequest(
    const aap_protobuf::service::control::message::ChannelOpenRequest & request
) =0
```


### function onChannelError

```cpp
virtual void onChannelError(
    const error::Error & e
) =0
```


### function onMetadataUpdate

```cpp
virtual void onMetadataUpdate(
    const aap_protobuf::service::mediaplayback::message::MediaPlaybackMetadata & metadata
) =0
```


### function onPlaybackUpdate

```cpp
virtual void onPlaybackUpdate(
    const aap_protobuf::service::mediaplayback::message::MediaPlaybackStatus & playback
) =0
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000