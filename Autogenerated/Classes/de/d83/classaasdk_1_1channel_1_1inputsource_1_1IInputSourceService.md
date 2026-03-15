---
title: aasdk::channel::inputsource::IInputSourceService

---

# aasdk::channel::inputsource::IInputSourceService






`#include <IInputSourceService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::inputsource::InputSourceService](/Classes/d3/db2/classaasdk_1_1channel_1_1inputsource_1_1InputSourceService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IInputSourceService](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md) > | **[Pointer](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IInputSourceService](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md#function-iinputsourceservice)**() =default |
| virtual | **[~IInputSourceService](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md#function-~iinputsourceservice)**() =default |
| virtual void | **[receive](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md#function-receive)**([IInputSourceServiceEventHandler::Pointer](/Classes/d7/d71/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendInputReport](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md#function-sendinputreport)**(const aap_protobuf::service::inputsource::message::InputReport & indication, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendKeyBindingResponse](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md#function-sendkeybindingresponse)**(const aap_protobuf::service::media::sink::message::KeyBindingResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<IInputSourceService> aasdk::channel::inputsource::IInputSourceService::Pointer;
```


## Public Functions Documentation

### function IInputSourceService

```cpp
IInputSourceService() =default
```


### function ~IInputSourceService

```cpp
virtual ~IInputSourceService() =default
```


### function receive

```cpp
virtual void receive(
    IInputSourceServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::inputsource::InputSourceService::receive](/Classes/d3/db2/classaasdk_1_1channel_1_1inputsource_1_1InputSourceService.md#function-receive)


### function sendChannelOpenResponse

```cpp
virtual void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) =0
```


### function sendInputReport

```cpp
virtual void sendInputReport(
    const aap_protobuf::service::inputsource::message::InputReport & indication,
    SendPromise::Pointer promise
) =0
```


### function sendKeyBindingResponse

```cpp
virtual void sendKeyBindingResponse(
    const aap_protobuf::service::media::sink::message::KeyBindingResponse & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000