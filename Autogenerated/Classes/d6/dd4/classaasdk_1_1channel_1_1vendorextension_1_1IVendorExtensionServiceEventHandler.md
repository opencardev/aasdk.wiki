---
title: aasdk::channel::vendorextension::IVendorExtensionServiceEventHandler

---

# aasdk::channel::vendorextension::IVendorExtensionServiceEventHandler






`#include <IVendorExtensionServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IVendorExtensionServiceEventHandler](/Classes/d6/dd4/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionServiceEventHandler.md) > | **[Pointer](/Classes/d6/dd4/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IVendorExtensionServiceEventHandler](/Classes/d6/dd4/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionServiceEventHandler.md#function-ivendorextensionserviceeventhandler)**() =default |
| virtual | **[~IVendorExtensionServiceEventHandler](/Classes/d6/dd4/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionServiceEventHandler.md#function-~ivendorextensionserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/d6/dd4/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onChannelError](/Classes/d6/dd4/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IVendorExtensionServiceEventHandler> aasdk::channel::vendorextension::IVendorExtensionServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function IVendorExtensionServiceEventHandler

```cpp
IVendorExtensionServiceEventHandler() =default
```


### function ~IVendorExtensionServiceEventHandler

```cpp
virtual ~IVendorExtensionServiceEventHandler() =default
```


### function onChannelOpenRequest

```cpp
virtual void onChannelOpenRequest(
    const aap_protobuf::service::control::message::ChannelOpenRequest & request
) =0
```


### function onChannelError

```cpp
virtual void onChannelError(
    const error::Error & e
) =0
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000