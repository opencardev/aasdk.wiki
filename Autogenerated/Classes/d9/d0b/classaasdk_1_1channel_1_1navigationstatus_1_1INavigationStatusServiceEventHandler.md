---
title: aasdk::channel::navigationstatus::INavigationStatusServiceEventHandler

---

# aasdk::channel::navigationstatus::INavigationStatusServiceEventHandler






`#include <INavigationStatusServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [INavigationStatusServiceEventHandler](/Classes/d9/d0b/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusServiceEventHandler.md) > | **[Pointer](/Classes/d9/d0b/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[INavigationStatusServiceEventHandler](/Classes/d9/d0b/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusServiceEventHandler.md#function-inavigationstatusserviceeventhandler)**() =default |
| virtual | **[~INavigationStatusServiceEventHandler](/Classes/d9/d0b/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusServiceEventHandler.md#function-~inavigationstatusserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/d9/d0b/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onChannelError](/Classes/d9/d0b/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |
| virtual void | **[onStatusUpdate](/Classes/d9/d0b/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusServiceEventHandler.md#function-onstatusupdate)**(const aap_protobuf::service::navigationstatus::message::NavigationStatus & navStatus) =0 |
| virtual void | **[onTurnEvent](/Classes/d9/d0b/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusServiceEventHandler.md#function-onturnevent)**(const aap_protobuf::service::navigationstatus::message::NavigationNextTurnEvent & turnEvent) =0 |
| virtual void | **[onDistanceEvent](/Classes/d9/d0b/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusServiceEventHandler.md#function-ondistanceevent)**(const aap_protobuf::service::navigationstatus::message::NavigationNextTurnDistanceEvent & distanceEvent) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<INavigationStatusServiceEventHandler> aasdk::channel::navigationstatus::INavigationStatusServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function INavigationStatusServiceEventHandler

```cpp
INavigationStatusServiceEventHandler() =default
```


### function ~INavigationStatusServiceEventHandler

```cpp
virtual ~INavigationStatusServiceEventHandler() =default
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


### function onStatusUpdate

```cpp
virtual void onStatusUpdate(
    const aap_protobuf::service::navigationstatus::message::NavigationStatus & navStatus
) =0
```


### function onTurnEvent

```cpp
virtual void onTurnEvent(
    const aap_protobuf::service::navigationstatus::message::NavigationNextTurnEvent & turnEvent
) =0
```


### function onDistanceEvent

```cpp
virtual void onDistanceEvent(
    const aap_protobuf::service::navigationstatus::message::NavigationNextTurnDistanceEvent & distanceEvent
) =0
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000