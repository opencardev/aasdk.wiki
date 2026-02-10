---
title: aasdk::channel::sensorsource::ISensorSourceServiceEventHandler

---

# aasdk::channel::sensorsource::ISensorSourceServiceEventHandler






`#include <ISensorSourceServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [ISensorSourceServiceEventHandler](/Classes/d4/d1c/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceServiceEventHandler.md) > | **[Pointer](/Classes/d4/d1c/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ISensorSourceServiceEventHandler](/Classes/d4/d1c/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceServiceEventHandler.md#function-isensorsourceserviceeventhandler)**() =default |
| virtual | **[~ISensorSourceServiceEventHandler](/Classes/d4/d1c/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceServiceEventHandler.md#function-~isensorsourceserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/d4/d1c/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onSensorStartRequest](/Classes/d4/d1c/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceServiceEventHandler.md#function-onsensorstartrequest)**(const aap_protobuf::service::sensorsource::message::SensorRequest & request) =0 |
| virtual void | **[onChannelError](/Classes/d4/d1c/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<ISensorSourceServiceEventHandler> aasdk::channel::sensorsource::ISensorSourceServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function ISensorSourceServiceEventHandler

```cpp
ISensorSourceServiceEventHandler() =default
```


### function ~ISensorSourceServiceEventHandler

```cpp
virtual ~ISensorSourceServiceEventHandler() =default
```


### function onChannelOpenRequest

```cpp
virtual void onChannelOpenRequest(
    const aap_protobuf::service::control::message::ChannelOpenRequest & request
) =0
```


### function onSensorStartRequest

```cpp
virtual void onSensorStartRequest(
    const aap_protobuf::service::sensorsource::message::SensorRequest & request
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