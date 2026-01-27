---
title: aasdk::channel::control::IControlServiceChannel

---

# aasdk::channel::control::IControlServiceChannel






`#include <IControlServiceChannel.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::control::ControlServiceChannel](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IControlServiceChannel](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md) > | **[Pointer](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IControlServiceChannel](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-icontrolservicechannel)**() =default |
| virtual | **[~IControlServiceChannel](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-~icontrolservicechannel)**() =default |
| virtual void | **[receive](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-receive)**([IControlServiceChannelEventHandler::Pointer](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendVersionRequest](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-sendversionrequest)**([SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendHandshake](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-sendhandshake)**([common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) handshakeBuffer, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendAuthComplete](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-sendauthcomplete)**(const aap_protobuf::service::control::message::AuthResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendServiceDiscoveryResponse](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-sendservicediscoveryresponse)**(const aap_protobuf::service::control::message::ServiceDiscoveryResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendAudioFocusResponse](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-sendaudiofocusresponse)**(const aap_protobuf::service::control::message::AudioFocusNotification & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendShutdownRequest](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-sendshutdownrequest)**(const aap_protobuf::service::control::message::ByeByeRequest & request, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendShutdownResponse](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-sendshutdownresponse)**(const aap_protobuf::service::control::message::ByeByeResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendNavigationFocusResponse](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-sendnavigationfocusresponse)**(const aap_protobuf::service::control::message::NavFocusNotification & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendVoiceSessionFocusResponse](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-sendvoicesessionfocusresponse)**(const aap_protobuf::service::control::message::VoiceSessionNotification & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendPingRequest](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-sendpingrequest)**(const aap_protobuf::service::control::message::PingRequest & request, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendPingResponse](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-sendpingresponse)**(const aap_protobuf::service::control::message::PingResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<IControlServiceChannel> aasdk::channel::control::IControlServiceChannel::Pointer;
```


## Public Functions Documentation

### function IControlServiceChannel

```cpp
IControlServiceChannel() =default
```


### function ~IControlServiceChannel

```cpp
virtual ~IControlServiceChannel() =default
```


### function receive

```cpp
virtual void receive(
    IControlServiceChannelEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::control::ControlServiceChannel::receive](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-receive)


### function sendVersionRequest

```cpp
virtual void sendVersionRequest(
    SendPromise::Pointer promise
) =0
```


### function sendHandshake

```cpp
virtual void sendHandshake(
    common::Data handshakeBuffer,
    SendPromise::Pointer promise
) =0
```


### function sendAuthComplete

```cpp
virtual void sendAuthComplete(
    const aap_protobuf::service::control::message::AuthResponse & response,
    SendPromise::Pointer promise
) =0
```


### function sendServiceDiscoveryResponse

```cpp
virtual void sendServiceDiscoveryResponse(
    const aap_protobuf::service::control::message::ServiceDiscoveryResponse & response,
    SendPromise::Pointer promise
) =0
```


### function sendAudioFocusResponse

```cpp
virtual void sendAudioFocusResponse(
    const aap_protobuf::service::control::message::AudioFocusNotification & response,
    SendPromise::Pointer promise
) =0
```


### function sendShutdownRequest

```cpp
virtual void sendShutdownRequest(
    const aap_protobuf::service::control::message::ByeByeRequest & request,
    SendPromise::Pointer promise
) =0
```


### function sendShutdownResponse

```cpp
virtual void sendShutdownResponse(
    const aap_protobuf::service::control::message::ByeByeResponse & response,
    SendPromise::Pointer promise
) =0
```


### function sendNavigationFocusResponse

```cpp
virtual void sendNavigationFocusResponse(
    const aap_protobuf::service::control::message::NavFocusNotification & response,
    SendPromise::Pointer promise
) =0
```


### function sendVoiceSessionFocusResponse

```cpp
virtual void sendVoiceSessionFocusResponse(
    const aap_protobuf::service::control::message::VoiceSessionNotification & response,
    SendPromise::Pointer promise
) =0
```


### function sendPingRequest

```cpp
virtual void sendPingRequest(
    const aap_protobuf::service::control::message::PingRequest & request,
    SendPromise::Pointer promise
) =0
```


### function sendPingResponse

```cpp
virtual void sendPingResponse(
    const aap_protobuf::service::control::message::PingResponse & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000