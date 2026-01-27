---
title: aasdk::usb::AccessoryModeQuery

---

# aasdk::usb::AccessoryModeQuery






`#include <AccessoryModeQuery.hpp>`

Inherits from [aasdk::usb::IAccessoryModeQuery](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md)

Inherited by [aasdk::usb::AccessoryModeProtocolVersionQuery](/Classes/d3/d07/classaasdk_1_1usb_1_1AccessoryModeProtocolVersionQuery.md), [aasdk::usb::AccessoryModeSendStringQuery](/Classes/d7/d19/classaasdk_1_1usb_1_1AccessoryModeSendStringQuery.md), [aasdk::usb::AccessoryModeStartQuery](/Classes/dd/dcd/classaasdk_1_1usb_1_1AccessoryModeStartQuery.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#function-accessorymodequery)**([boost::asio::io_service](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise) & ioService, [IUSBEndpoint::Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer) usbEndpoint) |
| | **[AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#function-accessorymodequery)**([const](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise)[AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md) & ) =delete |
| [AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md) & | **[operator=](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#function-operator=)**([const](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise)[AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md) & ) =delete |
| virtual [void](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise) | **[cancel](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#function-cancel)**() override |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [boost::asio::io_service::strand](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise) | **[strand_](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#variable-strand-)**  |
| [IUSBEndpoint::Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer) | **[usbEndpoint_](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#variable-usbendpoint-)**  |
| [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) | **[data_](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#variable-data-)**  |
| [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[promise_](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#variable-promise-)**  |
| [constexpr](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise)[uint32_t](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise) | **[cTransferTimeoutMs](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#variable-ctransfertimeoutms)**  |
| [constexpr](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise)[uint32_t](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise) | **[USB_TYPE_VENDOR](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#variable-usb-type-vendor)**  |

## Additional inherited members

**Public Types inherited from [aasdk::usb::IAccessoryModeQuery](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md)**

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [IAccessoryModeQuery](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md) > | **[Pointer](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [IUSBEndpoint::Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer) > | **[Promise](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise)**  |

**Public Functions inherited from [aasdk::usb::IAccessoryModeQuery](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IAccessoryModeQuery](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#function-iaccessorymodequery)**() =default |
| virtual | **[~IAccessoryModeQuery](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#function-~iaccessorymodequery)**() =default |
| virtual [void](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise) | **[start](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#function-start)**([Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |


## Public Functions Documentation

### function AccessoryModeQuery

```cpp
AccessoryModeQuery(
    boost::asio::io_service & ioService,
    IUSBEndpoint::Pointer usbEndpoint
)
```


### function AccessoryModeQuery

```cpp
AccessoryModeQuery(
    constAccessoryModeQuery & 
) =delete
```


### function operator=

```cpp
AccessoryModeQuery & operator=(
    constAccessoryModeQuery & 
) =delete
```


### function cancel

```cpp
virtual void cancel() override
```


**Reimplements**: [aasdk::usb::IAccessoryModeQuery::cancel](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#function-cancel)


## Protected Attributes Documentation

### variable strand_

```cpp
boost::asio::io_service::strand strand_;
```


### variable usbEndpoint_

```cpp
IUSBEndpoint::Pointer usbEndpoint_;
```


### variable data_

```cpp
common::Data data_;
```


### variable promise_

```cpp
Promise::Pointer promise_;
```


### variable cTransferTimeoutMs

```cpp
static constexpruint32_t cTransferTimeoutMs = 1000;
```


### variable USB_TYPE_VENDOR

```cpp
static constexpruint32_t USB_TYPE_VENDOR = 0x40;
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000