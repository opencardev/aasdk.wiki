---
title: aasdk::channel::phonestatus::IPhoneStatusServiceEventHandler

---

# aasdk::channel::phonestatus::IPhoneStatusServiceEventHandler






`#include <IPhoneStatusServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IPhoneStatusServiceEventHandler](/Classes/dd/d0d/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusServiceEventHandler.md) > | **[Pointer](/Classes/dd/d0d/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IPhoneStatusServiceEventHandler](/Classes/dd/d0d/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusServiceEventHandler.md#function-iphonestatusserviceeventhandler)**() =default |
| virtual | **[~IPhoneStatusServiceEventHandler](/Classes/dd/d0d/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusServiceEventHandler.md#function-~iphonestatusserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/dd/d0d/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onChannelError](/Classes/dd/d0d/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IPhoneStatusServiceEventHandler> aasdk::channel::phonestatus::IPhoneStatusServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function IPhoneStatusServiceEventHandler

```cpp
IPhoneStatusServiceEventHandler() =default
```


### function ~IPhoneStatusServiceEventHandler

```cpp
virtual ~IPhoneStatusServiceEventHandler() =default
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