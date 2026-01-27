---
title: aasdk::channel::sensorsource::ISensorSourceService

---

# aasdk::channel::sensorsource::ISensorSourceService






`#include <ISensorSourceService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::sensorsource::SensorSourceService](/Classes/de/d22/classaasdk_1_1channel_1_1sensorsource_1_1SensorSourceService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [ISensorSourceService](/Classes/dd/d07/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceService.md) > | **[Pointer](/Classes/dd/d07/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ISensorSourceService](/Classes/dd/d07/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceService.md#function-isensorsourceservice)**() =default |
| virtual | **[~ISensorSourceService](/Classes/dd/d07/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceService.md#function-~isensorsourceservice)**() =default |
| virtual void | **[receive](/Classes/dd/d07/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceService.md#function-receive)**([ISensorSourceServiceEventHandler::Pointer](/Classes/d4/d1c/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/dd/d07/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendSensorEventIndication](/Classes/dd/d07/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceService.md#function-sendsensoreventindication)**(const aap_protobuf::service::sensorsource::message::SensorBatch & indication, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendSensorStartResponse](/Classes/dd/d07/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceService.md#function-sendsensorstartresponse)**(const aap_protobuf::service::sensorsource::message::SensorStartResponseMessage & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<ISensorSourceService> aasdk::channel::sensorsource::ISensorSourceService::Pointer;
```


## Public Functions Documentation

### function ISensorSourceService

```cpp
ISensorSourceService() =default
```


### function ~ISensorSourceService

```cpp
virtual ~ISensorSourceService() =default
```


### function receive

```cpp
virtual void receive(
    ISensorSourceServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::sensorsource::SensorSourceService::receive](/Classes/de/d22/classaasdk_1_1channel_1_1sensorsource_1_1SensorSourceService.md#function-receive)


### function sendChannelOpenResponse

```cpp
virtual void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) =0
```


### function sendSensorEventIndication

```cpp
virtual void sendSensorEventIndication(
    const aap_protobuf::service::sensorsource::message::SensorBatch & indication,
    SendPromise::Pointer promise
) =0
```


### function sendSensorStartResponse

```cpp
virtual void sendSensorStartResponse(
    const aap_protobuf::service::sensorsource::message::SensorStartResponseMessage & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000