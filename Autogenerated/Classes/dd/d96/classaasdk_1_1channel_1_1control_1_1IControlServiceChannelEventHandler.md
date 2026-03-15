---
title: aasdk::channel::control::IControlServiceChannelEventHandler

---

# aasdk::channel::control::IControlServiceChannelEventHandler






`#include <IControlServiceChannelEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IControlServiceChannelEventHandler](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md) > | **[Pointer](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IControlServiceChannelEventHandler](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-icontrolservicechanneleventhandler)**() =default |
| virtual | **[~IControlServiceChannelEventHandler](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-~icontrolservicechanneleventhandler)**() =default |
| virtual void | **[onVersionResponse](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-onversionresponse)**(uint16_t majorCode, uint16_t minorCode, aap_protobuf::shared::MessageStatus status) =0 |
| virtual void | **[onHandshake](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-onhandshake)**(const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & payload) =0 |
| virtual void | **[onServiceDiscoveryRequest](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-onservicediscoveryrequest)**(const aap_protobuf::service::control::message::ServiceDiscoveryRequest & request) =0 |
| virtual void | **[onAudioFocusRequest](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-onaudiofocusrequest)**(const aap_protobuf::service::control::message::AudioFocusRequest & request) =0 |
| virtual void | **[onByeByeRequest](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-onbyebyerequest)**(const aap_protobuf::service::control::message::ByeByeRequest & request) =0 |
| virtual void | **[onByeByeResponse](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-onbyebyeresponse)**(const aap_protobuf::service::control::message::ByeByeResponse & response) =0 |
| virtual void | **[onBatteryStatusNotification](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-onbatterystatusnotification)**(const aap_protobuf::service::control::message::BatteryStatusNotification & notification) =0 |
| virtual void | **[onNavigationFocusRequest](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-onnavigationfocusrequest)**(const aap_protobuf::service::control::message::NavFocusRequestNotification & request) =0 |
| virtual void | **[onVoiceSessionRequest](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-onvoicesessionrequest)**(const aap_protobuf::service::control::message::VoiceSessionNotification & request) =0 |
| virtual void | **[onPingRequest](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-onpingrequest)**(const aap_protobuf::service::control::message::PingRequest & request) =0 |
| virtual void | **[onPingResponse](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-onpingresponse)**(const aap_protobuf::service::control::message::PingResponse & response) =0 |
| virtual void | **[onChannelError](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IControlServiceChannelEventHandler> aasdk::channel::control::IControlServiceChannelEventHandler::Pointer;
```


## Public Functions Documentation

### function IControlServiceChannelEventHandler

```cpp
IControlServiceChannelEventHandler() =default
```


### function ~IControlServiceChannelEventHandler

```cpp
virtual ~IControlServiceChannelEventHandler() =default
```


### function onVersionResponse

```cpp
virtual void onVersionResponse(
    uint16_t majorCode,
    uint16_t minorCode,
    aap_protobuf::shared::MessageStatus status
) =0
```


### function onHandshake

```cpp
virtual void onHandshake(
    const common::DataConstBuffer & payload
) =0
```


### function onServiceDiscoveryRequest

```cpp
virtual void onServiceDiscoveryRequest(
    const aap_protobuf::service::control::message::ServiceDiscoveryRequest & request
) =0
```


### function onAudioFocusRequest

```cpp
virtual void onAudioFocusRequest(
    const aap_protobuf::service::control::message::AudioFocusRequest & request
) =0
```


### function onByeByeRequest

```cpp
virtual void onByeByeRequest(
    const aap_protobuf::service::control::message::ByeByeRequest & request
) =0
```


### function onByeByeResponse

```cpp
virtual void onByeByeResponse(
    const aap_protobuf::service::control::message::ByeByeResponse & response
) =0
```


### function onBatteryStatusNotification

```cpp
virtual void onBatteryStatusNotification(
    const aap_protobuf::service::control::message::BatteryStatusNotification & notification
) =0
```


### function onNavigationFocusRequest

```cpp
virtual void onNavigationFocusRequest(
    const aap_protobuf::service::control::message::NavFocusRequestNotification & request
) =0
```


### function onVoiceSessionRequest

```cpp
virtual void onVoiceSessionRequest(
    const aap_protobuf::service::control::message::VoiceSessionNotification & request
) =0
```


### function onPingRequest

```cpp
virtual void onPingRequest(
    const aap_protobuf::service::control::message::PingRequest & request
) =0
```


### function onPingResponse

```cpp
virtual void onPingResponse(
    const aap_protobuf::service::control::message::PingResponse & response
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