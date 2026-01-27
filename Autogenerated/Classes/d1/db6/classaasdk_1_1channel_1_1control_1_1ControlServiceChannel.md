---
title: aasdk::channel::control::ControlServiceChannel

---

# aasdk::channel::control::ControlServiceChannel






`#include <ControlServiceChannel.hpp>`

Inherits from [aasdk::channel::control::IControlServiceChannel](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md), [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md), std::enable_shared_from_this< ControlServiceChannel >, [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ControlServiceChannel](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-controlservicechannel)**(boost::asio::io_service::strand & strand, [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) messenger) |
| virtual void | **[receive](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-receive)**([IControlServiceChannelEventHandler::Pointer](/Classes/dd/d96/classaasdk_1_1channel_1_1control_1_1IControlServiceChannelEventHandler.md#typedef-pointer) eventHandler) override |
| void | **[sendVersionRequest](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-sendversionrequest)**([SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendHandshake](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-sendhandshake)**([common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) handshakeBuffer, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendAuthComplete](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-sendauthcomplete)**(const aap_protobuf::service::control::message::AuthResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendServiceDiscoveryResponse](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-sendservicediscoveryresponse)**(const aap_protobuf::service::control::message::ServiceDiscoveryResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendAudioFocusResponse](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-sendaudiofocusresponse)**(const aap_protobuf::service::control::message::AudioFocusNotification & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendShutdownRequest](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-sendshutdownrequest)**(const aap_protobuf::service::control::message::ByeByeRequest & request, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendShutdownResponse](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-sendshutdownresponse)**(const aap_protobuf::service::control::message::ByeByeResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendVoiceSessionFocusResponse](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-sendvoicesessionfocusresponse)**(const aap_protobuf::service::control::message::VoiceSessionNotification & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendNavigationFocusResponse](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-sendnavigationfocusresponse)**(const aap_protobuf::service::control::message::NavFocusNotification & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendPingRequest](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-sendpingrequest)**(const aap_protobuf::service::control::message::PingRequest & request, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendPingResponse](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md#function-sendpingresponse)**(const aap_protobuf::service::control::message::PingResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

## Additional inherited members

**Public Types inherited from [aasdk::channel::control::IControlServiceChannel](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IControlServiceChannel](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md) > | **[Pointer](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#typedef-pointer)**  |

**Public Functions inherited from [aasdk::channel::control::IControlServiceChannel](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IControlServiceChannel](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-icontrolservicechannel)**() =default |
| virtual | **[~IControlServiceChannel](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-~icontrolservicechannel)**() =default |

**Public Functions inherited from [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md)**

|                | Name           |
| -------------- | -------------- |
| | **[Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-channel)**(boost::asio::io_service::strand & strand, [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) messenger, [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId) |
| virtual | **[~Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-~channel)**() =default |
| virtual [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[getId](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-getid)**() const override<br>Get the unique channel identifier (0-7).  |
| void | **[send](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-send)**([messenger::Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

**Protected Attributes inherited from [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md)**

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service::strand & | **[strand_](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#variable-strand-)**  |
| [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) | **[messenger_](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#variable-messenger-)**  |
| [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[channelId_](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#variable-channelid-)**  |

**Public Functions inherited from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-ichannel)**() =default |
| virtual | **[~IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-~ichannel)**() =default |
| virtual [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[getId](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-getid)**() const =0<br>Get the unique channel identifier (0-7).  |
| virtual void | **[send](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-send)**([messenger::Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0<br>Asynchronously send a message on this channel.  |


## Public Functions Documentation

### function ControlServiceChannel

```cpp
ControlServiceChannel(
    boost::asio::io_service::strand & strand,
    messenger::IMessenger::Pointer messenger
)
```


### function receive

```cpp
virtual void receive(
    IControlServiceChannelEventHandler::Pointer eventHandler
) override
```


**Reimplements**: [aasdk::channel::control::IControlServiceChannel::receive](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md#function-receive)


### function sendVersionRequest

```cpp
void sendVersionRequest(
    SendPromise::Pointer promise
) override
```


### function sendHandshake

```cpp
void sendHandshake(
    common::Data handshakeBuffer,
    SendPromise::Pointer promise
) override
```


### function sendAuthComplete

```cpp
void sendAuthComplete(
    const aap_protobuf::service::control::message::AuthResponse & response,
    SendPromise::Pointer promise
) override
```


### function sendServiceDiscoveryResponse

```cpp
void sendServiceDiscoveryResponse(
    const aap_protobuf::service::control::message::ServiceDiscoveryResponse & response,
    SendPromise::Pointer promise
) override
```


### function sendAudioFocusResponse

```cpp
void sendAudioFocusResponse(
    const aap_protobuf::service::control::message::AudioFocusNotification & response,
    SendPromise::Pointer promise
) override
```


### function sendShutdownRequest

```cpp
void sendShutdownRequest(
    const aap_protobuf::service::control::message::ByeByeRequest & request,
    SendPromise::Pointer promise
) override
```


### function sendShutdownResponse

```cpp
void sendShutdownResponse(
    const aap_protobuf::service::control::message::ByeByeResponse & response,
    SendPromise::Pointer promise
) override
```


### function sendVoiceSessionFocusResponse

```cpp
void sendVoiceSessionFocusResponse(
    const aap_protobuf::service::control::message::VoiceSessionNotification & response,
    SendPromise::Pointer promise
) override
```


### function sendNavigationFocusResponse

```cpp
void sendNavigationFocusResponse(
    const aap_protobuf::service::control::message::NavFocusNotification & response,
    SendPromise::Pointer promise
) override
```


### function sendPingRequest

```cpp
void sendPingRequest(
    const aap_protobuf::service::control::message::PingRequest & request,
    SendPromise::Pointer promise
) override
```


### function sendPingResponse

```cpp
void sendPingResponse(
    const aap_protobuf::service::control::message::PingResponse & response,
    SendPromise::Pointer promise
) override
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000