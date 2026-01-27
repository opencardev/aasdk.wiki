---
title: aasdk::channel::mediabrowser::IMediaBrowserService

---

# aasdk::channel::mediabrowser::IMediaBrowserService






`#include <IMediaBrowserService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::mediabrowser::MediaBrowserService](/Classes/dd/deb/classaasdk_1_1channel_1_1mediabrowser_1_1MediaBrowserService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMediaBrowserService](/Classes/d7/de2/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserService.md) > | **[Pointer](/Classes/d7/de2/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IMediaBrowserService](/Classes/d7/de2/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserService.md#function-imediabrowserservice)**() =default |
| virtual | **[~IMediaBrowserService](/Classes/d7/de2/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserService.md#function-~imediabrowserservice)**() =default |
| virtual void | **[receive](/Classes/d7/de2/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserService.md#function-receive)**([IMediaBrowserServiceEventHandler::Pointer](/Classes/df/dd3/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/d7/de2/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<IMediaBrowserService> aasdk::channel::mediabrowser::IMediaBrowserService::Pointer;
```


## Public Functions Documentation

### function IMediaBrowserService

```cpp
IMediaBrowserService() =default
```


### function ~IMediaBrowserService

```cpp
virtual ~IMediaBrowserService() =default
```


### function receive

```cpp
virtual void receive(
    IMediaBrowserServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::mediabrowser::MediaBrowserService::receive](/Classes/dd/deb/classaasdk_1_1channel_1_1mediabrowser_1_1MediaBrowserService.md#function-receive)


### function sendChannelOpenResponse

```cpp
virtual void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000