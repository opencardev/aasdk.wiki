---
title: aasdk::channel::inputsource::InputSourceService

---

# aasdk::channel::inputsource::InputSourceService






`#include <InputSourceService.hpp>`

Inherits from [aasdk::channel::inputsource::IInputSourceService](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md), [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md), std::enable_shared_from_this< InputSourceService >, [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[InputSourceService](/Classes/d3/db2/classaasdk_1_1channel_1_1inputsource_1_1InputSourceService.md#function-inputsourceservice)**(boost::asio::io_service::strand & strand, [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) messenger) |
| virtual void | **[receive](/Classes/d3/db2/classaasdk_1_1channel_1_1inputsource_1_1InputSourceService.md#function-receive)**([IInputSourceServiceEventHandler::Pointer](/Classes/d7/d71/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceServiceEventHandler.md#typedef-pointer) eventHandler) override |
| void | **[sendChannelOpenResponse](/Classes/d3/db2/classaasdk_1_1channel_1_1inputsource_1_1InputSourceService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendInputReport](/Classes/d3/db2/classaasdk_1_1channel_1_1inputsource_1_1InputSourceService.md#function-sendinputreport)**(const aap_protobuf::service::inputsource::message::InputReport & indication, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendKeyBindingResponse](/Classes/d3/db2/classaasdk_1_1channel_1_1inputsource_1_1InputSourceService.md#function-sendkeybindingresponse)**(const aap_protobuf::service::media::sink::message::KeyBindingResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

## Additional inherited members

**Public Types inherited from [aasdk::channel::inputsource::IInputSourceService](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IInputSourceService](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md) > | **[Pointer](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md#typedef-pointer)**  |

**Public Functions inherited from [aasdk::channel::inputsource::IInputSourceService](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IInputSourceService](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md#function-iinputsourceservice)**() =default |
| virtual | **[~IInputSourceService](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md#function-~iinputsourceservice)**() =default |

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

### function InputSourceService

```cpp
InputSourceService(
    boost::asio::io_service::strand & strand,
    messenger::IMessenger::Pointer messenger
)
```


### function receive

```cpp
virtual void receive(
    IInputSourceServiceEventHandler::Pointer eventHandler
) override
```


**Reimplements**: [aasdk::channel::inputsource::IInputSourceService::receive](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md#function-receive)


### function sendChannelOpenResponse

```cpp
void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) override
```


### function sendInputReport

```cpp
void sendInputReport(
    const aap_protobuf::service::inputsource::message::InputReport & indication,
    SendPromise::Pointer promise
) override
```


### function sendKeyBindingResponse

```cpp
void sendKeyBindingResponse(
    const aap_protobuf::service::media::sink::message::KeyBindingResponse & response,
    SendPromise::Pointer promise
) override
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000