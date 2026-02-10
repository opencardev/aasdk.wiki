---
title: aasdk::usb::IAccessoryModeQuery

---

# aasdk::usb::IAccessoryModeQuery






`#include <IAccessoryModeQuery.hpp>`

Inherited by [aasdk::usb::AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [IAccessoryModeQuery](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md) > | **[Pointer](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [IUSBEndpoint::Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer) > | **[Promise](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IAccessoryModeQuery](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#function-iaccessorymodequery)**() =default |
| virtual | **[~IAccessoryModeQuery](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#function-~iaccessorymodequery)**() =default |
| virtual [void](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise) | **[start](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#function-start)**([Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual [void](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise) | **[cancel](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#function-cancel)**() =0 |

## Public Types Documentation

### using Pointer

```cpp
using aasdk::usb::IAccessoryModeQuery::Pointer =  std::shared_ptr<IAccessoryModeQuery>;
```


### using Promise

```cpp
using aasdk::usb::IAccessoryModeQuery::Promise =  io::Promise<IUSBEndpoint::Pointer>;
```


## Public Functions Documentation

### function IAccessoryModeQuery

```cpp
IAccessoryModeQuery() =default
```


### function ~IAccessoryModeQuery

```cpp
virtual ~IAccessoryModeQuery() =default
```


### function start

```cpp
virtual void start(
    Promise::Pointer promise
) =0
```


**Reimplemented by**: [aasdk::usb::AccessoryModeProtocolVersionQuery::start](/Classes/d3/d07/classaasdk_1_1usb_1_1AccessoryModeProtocolVersionQuery.md#function-start), [aasdk::usb::AccessoryModeSendStringQuery::start](/Classes/d7/d19/classaasdk_1_1usb_1_1AccessoryModeSendStringQuery.md#function-start), [aasdk::usb::AccessoryModeStartQuery::start](/Classes/dd/dcd/classaasdk_1_1usb_1_1AccessoryModeStartQuery.md#function-start)


### function cancel

```cpp
virtual void cancel() =0
```


**Reimplemented by**: [aasdk::usb::AccessoryModeQuery::cancel](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#function-cancel)


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000