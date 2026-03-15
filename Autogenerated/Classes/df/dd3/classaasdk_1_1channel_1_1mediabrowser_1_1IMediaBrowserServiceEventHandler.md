---
title: aasdk::channel::mediabrowser::IMediaBrowserServiceEventHandler

---

# aasdk::channel::mediabrowser::IMediaBrowserServiceEventHandler






`#include <IMediaBrowserServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMediaBrowserServiceEventHandler](/Classes/df/dd3/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserServiceEventHandler.md) > | **[Pointer](/Classes/df/dd3/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IMediaBrowserServiceEventHandler](/Classes/df/dd3/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserServiceEventHandler.md#function-imediabrowserserviceeventhandler)**() =default |
| virtual | **[~IMediaBrowserServiceEventHandler](/Classes/df/dd3/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserServiceEventHandler.md#function-~imediabrowserserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/df/dd3/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onChannelError](/Classes/df/dd3/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IMediaBrowserServiceEventHandler> aasdk::channel::mediabrowser::IMediaBrowserServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function IMediaBrowserServiceEventHandler

```cpp
IMediaBrowserServiceEventHandler() =default
```


### function ~IMediaBrowserServiceEventHandler

```cpp
virtual ~IMediaBrowserServiceEventHandler() =default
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

Updated on 2026-03-15 at 09:02:41 +0000