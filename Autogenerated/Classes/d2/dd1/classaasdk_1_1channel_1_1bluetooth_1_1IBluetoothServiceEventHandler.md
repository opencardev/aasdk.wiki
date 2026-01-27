---
title: aasdk::channel::bluetooth::IBluetoothServiceEventHandler

---

# aasdk::channel::bluetooth::IBluetoothServiceEventHandler






`#include <IBluetoothServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IBluetoothServiceEventHandler](/Classes/d2/dd1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothServiceEventHandler.md) > | **[Pointer](/Classes/d2/dd1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IBluetoothServiceEventHandler](/Classes/d2/dd1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothServiceEventHandler.md#function-ibluetoothserviceeventhandler)**() =default |
| virtual | **[~IBluetoothServiceEventHandler](/Classes/d2/dd1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothServiceEventHandler.md#function-~ibluetoothserviceeventhandler)**() =default |
| virtual void | **[onChannelOpenRequest](/Classes/d2/dd1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onBluetoothPairingRequest](/Classes/d2/dd1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothServiceEventHandler.md#function-onbluetoothpairingrequest)**(const aap_protobuf::service::bluetooth::message::BluetoothPairingRequest & request) =0 |
| virtual void | **[onBluetoothAuthenticationResult](/Classes/d2/dd1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothServiceEventHandler.md#function-onbluetoothauthenticationresult)**(const aap_protobuf::service::bluetooth::message::BluetoothAuthenticationResult & request) =0 |
| virtual void | **[onChannelError](/Classes/d2/dd1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IBluetoothServiceEventHandler> aasdk::channel::bluetooth::IBluetoothServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function IBluetoothServiceEventHandler

```cpp
IBluetoothServiceEventHandler() =default
```


### function ~IBluetoothServiceEventHandler

```cpp
virtual ~IBluetoothServiceEventHandler() =default
```


### function onChannelOpenRequest

```cpp
virtual void onChannelOpenRequest(
    const aap_protobuf::service::control::message::ChannelOpenRequest & request
) =0
```


### function onBluetoothPairingRequest

```cpp
virtual void onBluetoothPairingRequest(
    const aap_protobuf::service::bluetooth::message::BluetoothPairingRequest & request
) =0
```


### function onBluetoothAuthenticationResult

```cpp
virtual void onBluetoothAuthenticationResult(
    const aap_protobuf::service::bluetooth::message::BluetoothAuthenticationResult & request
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