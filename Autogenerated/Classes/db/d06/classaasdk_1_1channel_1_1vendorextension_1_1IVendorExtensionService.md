---
title: aasdk::channel::vendorextension::IVendorExtensionService

---

# aasdk::channel::vendorextension::IVendorExtensionService






`#include <IVendorExtensionService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::vendorextension::VendorExtensionService](/Classes/d9/dee/classaasdk_1_1channel_1_1vendorextension_1_1VendorExtensionService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IVendorExtensionService](/Classes/db/d06/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionService.md) > | **[Pointer](/Classes/db/d06/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IVendorExtensionService](/Classes/db/d06/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionService.md#function-ivendorextensionservice)**() =default |
| virtual | **[~IVendorExtensionService](/Classes/db/d06/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionService.md#function-~ivendorextensionservice)**() =default |
| virtual void | **[receive](/Classes/db/d06/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionService.md#function-receive)**([IVendorExtensionServiceEventHandler::Pointer](/Classes/d6/dd4/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/db/d06/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<IVendorExtensionService> aasdk::channel::vendorextension::IVendorExtensionService::Pointer;
```


## Public Functions Documentation

### function IVendorExtensionService

```cpp
IVendorExtensionService() =default
```


### function ~IVendorExtensionService

```cpp
virtual ~IVendorExtensionService() =default
```


### function receive

```cpp
virtual void receive(
    IVendorExtensionServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::vendorextension::VendorExtensionService::receive](/Classes/d9/dee/classaasdk_1_1channel_1_1vendorextension_1_1VendorExtensionService.md#function-receive)


### function sendChannelOpenResponse

```cpp
virtual void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000