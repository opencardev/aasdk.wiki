---
title: aasdk::channel::radio::IRadioServiceEventHandler

---

# aasdk::channel::radio::IRadioServiceEventHandler






`#include <IRadioServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IRadioServiceEventHandler](/Classes/d9/dc2/classaasdk_1_1channel_1_1radio_1_1IRadioServiceEventHandler.md) > | **[Pointer](/Classes/d9/dc2/classaasdk_1_1channel_1_1radio_1_1IRadioServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IRadioServiceEventHandler](/Classes/d9/dc2/classaasdk_1_1channel_1_1radio_1_1IRadioServiceEventHandler.md#function-iradioserviceeventhandler)**() =default |
| virtual | **[~IRadioServiceEventHandler](/Classes/d9/dc2/classaasdk_1_1channel_1_1radio_1_1IRadioServiceEventHandler.md#function-~iradioserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/d9/dc2/classaasdk_1_1channel_1_1radio_1_1IRadioServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onChannelError](/Classes/d9/dc2/classaasdk_1_1channel_1_1radio_1_1IRadioServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IRadioServiceEventHandler> aasdk::channel::radio::IRadioServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function IRadioServiceEventHandler

```cpp
IRadioServiceEventHandler() =default
```


### function ~IRadioServiceEventHandler

```cpp
virtual ~IRadioServiceEventHandler() =default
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