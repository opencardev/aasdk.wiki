---
title: aasdk::channel::genericnotification::IGenericNotificationServiceEventHandler

---

# aasdk::channel::genericnotification::IGenericNotificationServiceEventHandler






`#include <IGenericNotificationServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IGenericNotificationServiceEventHandler](/Classes/d9/dee/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationServiceEventHandler.md) > | **[Pointer](/Classes/d9/dee/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IGenericNotificationServiceEventHandler](/Classes/d9/dee/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationServiceEventHandler.md#function-igenericnotificationserviceeventhandler)**() =default |
| virtual | **[~IGenericNotificationServiceEventHandler](/Classes/d9/dee/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationServiceEventHandler.md#function-~igenericnotificationserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/d9/dee/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onChannelError](/Classes/d9/dee/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IGenericNotificationServiceEventHandler> aasdk::channel::genericnotification::IGenericNotificationServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function IGenericNotificationServiceEventHandler

```cpp
IGenericNotificationServiceEventHandler() =default
```


### function ~IGenericNotificationServiceEventHandler

```cpp
virtual ~IGenericNotificationServiceEventHandler() =default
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

Updated on 2026-02-10 at 19:22:35 +0000