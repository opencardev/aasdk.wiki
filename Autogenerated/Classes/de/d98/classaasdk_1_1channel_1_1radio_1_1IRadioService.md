---
title: aasdk::channel::radio::IRadioService

---

# aasdk::channel::radio::IRadioService






`#include <IRadioService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::radio::RadioService](/Classes/de/d62/classaasdk_1_1channel_1_1radio_1_1RadioService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IRadioService](/Classes/de/d98/classaasdk_1_1channel_1_1radio_1_1IRadioService.md) > | **[Pointer](/Classes/de/d98/classaasdk_1_1channel_1_1radio_1_1IRadioService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IRadioService](/Classes/de/d98/classaasdk_1_1channel_1_1radio_1_1IRadioService.md#function-iradioservice)**() =default |
| virtual | **[~IRadioService](/Classes/de/d98/classaasdk_1_1channel_1_1radio_1_1IRadioService.md#function-~iradioservice)**() =default |
| virtual void | **[receive](/Classes/de/d98/classaasdk_1_1channel_1_1radio_1_1IRadioService.md#function-receive)**([IRadioServiceEventHandler::Pointer](/Classes/d9/dc2/classaasdk_1_1channel_1_1radio_1_1IRadioServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/de/d98/classaasdk_1_1channel_1_1radio_1_1IRadioService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<IRadioService> aasdk::channel::radio::IRadioService::Pointer;
```


## Public Functions Documentation

### function IRadioService

```cpp
IRadioService() =default
```


### function ~IRadioService

```cpp
virtual ~IRadioService() =default
```


### function receive

```cpp
virtual void receive(
    IRadioServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::radio::RadioService::receive](/Classes/de/d62/classaasdk_1_1channel_1_1radio_1_1RadioService.md#function-receive)


### function sendChannelOpenResponse

```cpp
virtual void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000