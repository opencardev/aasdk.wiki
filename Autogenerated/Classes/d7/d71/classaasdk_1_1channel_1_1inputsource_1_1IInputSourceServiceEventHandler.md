---
title: aasdk::channel::inputsource::IInputSourceServiceEventHandler

---

# aasdk::channel::inputsource::IInputSourceServiceEventHandler






`#include <IInputSourceServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IInputSourceServiceEventHandler](/Classes/d7/d71/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceServiceEventHandler.md) > | **[Pointer](/Classes/d7/d71/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IInputSourceServiceEventHandler](/Classes/d7/d71/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceServiceEventHandler.md#function-iinputsourceserviceeventhandler)**() =default |
| virtual | **[~IInputSourceServiceEventHandler](/Classes/d7/d71/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceServiceEventHandler.md#function-~iinputsourceserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/d7/d71/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onKeyBindingRequest](/Classes/d7/d71/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceServiceEventHandler.md#function-onkeybindingrequest)**(const aap_protobuf::service::media::sink::message::KeyBindingRequest & request) =0 |
| virtual void | **[onChannelError](/Classes/d7/d71/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IInputSourceServiceEventHandler> aasdk::channel::inputsource::IInputSourceServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function IInputSourceServiceEventHandler

```cpp
IInputSourceServiceEventHandler() =default
```


### function ~IInputSourceServiceEventHandler

```cpp
virtual ~IInputSourceServiceEventHandler() =default
```


### function onChannelOpenRequest

```cpp
virtual void onChannelOpenRequest(
    const aap_protobuf::service::control::message::ChannelOpenRequest & request
) =0
```


### function onKeyBindingRequest

```cpp
virtual void onKeyBindingRequest(
    const aap_protobuf::service::media::sink::message::KeyBindingRequest & request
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