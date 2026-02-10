---
title: aasdk::usb::IAccessoryModeQueryChain

---

# aasdk::usb::IAccessoryModeQueryChain






`#include <IAccessoryModeQueryChain.hpp>`

Inherited by [aasdk::usb::AccessoryModeQueryChain](/Classes/d2/d0a/classaasdk_1_1usb_1_1AccessoryModeQueryChain.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [IAccessoryModeQueryChain](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md) > | **[Pointer](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) > | **[Promise](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#using-promise)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IAccessoryModeQueryChain](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#function-iaccessorymodequerychain)**() =default |
| virtual | **[~IAccessoryModeQueryChain](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#function-~iaccessorymodequerychain)**() =default |
| virtual [void](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#using-promise) | **[start](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#function-start)**([DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) handle, [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual [void](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#using-promise) | **[cancel](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#function-cancel)**() =0 |

## Public Types Documentation

### using Pointer

```cpp
using aasdk::usb::IAccessoryModeQueryChain::Pointer =  std::shared_ptr<IAccessoryModeQueryChain>;
```


### using Promise

```cpp
using aasdk::usb::IAccessoryModeQueryChain::Promise =  io::Promise<DeviceHandle>;
```


## Public Functions Documentation

### function IAccessoryModeQueryChain

```cpp
IAccessoryModeQueryChain() =default
```


### function ~IAccessoryModeQueryChain

```cpp
virtual ~IAccessoryModeQueryChain() =default
```


### function start

```cpp
virtual void start(
    DeviceHandle handle,
    Promise::Pointer promise
) =0
```


**Reimplemented by**: [aasdk::usb::AccessoryModeQueryChain::start](/Classes/d2/d0a/classaasdk_1_1usb_1_1AccessoryModeQueryChain.md#function-start)


### function cancel

```cpp
virtual void cancel() =0
```


**Reimplemented by**: [aasdk::usb::AccessoryModeQueryChain::cancel](/Classes/d2/d0a/classaasdk_1_1usb_1_1AccessoryModeQueryChain.md#function-cancel)


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000