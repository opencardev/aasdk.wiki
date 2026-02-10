---
title: aasdk::usb::AccessoryModeSendStringQuery

---

# aasdk::usb::AccessoryModeSendStringQuery






`#include <AccessoryModeSendStringQuery.hpp>`

Inherits from [aasdk::usb::AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md), std::enable_shared_from_this< AccessoryModeSendStringQuery >, [aasdk::usb::IAccessoryModeQuery](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[AccessoryModeSendStringQuery](/Classes/d7/d19/classaasdk_1_1usb_1_1AccessoryModeSendStringQuery.md#function-accessorymodesendstringquery)**([boost::asio::io_service](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise) & ioService, [IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md) & usbWrapper, [IUSBEndpoint::Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer) usbEndpoint, [AccessoryModeSendStringType](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#enum-accessorymodesendstringtype) sendStringType, [const](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise) std::string & queryValue) |
| virtual [void](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise) | **[start](/Classes/d7/d19/classaasdk_1_1usb_1_1AccessoryModeSendStringQuery.md#function-start)**([Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

## Additional inherited members

**Public Functions inherited from [aasdk::usb::AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md)**

|                | Name           |
| -------------- | -------------- |
| | **[AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#function-accessorymodequery)**([boost::asio::io_service](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise) & ioService, [IUSBEndpoint::Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer) usbEndpoint) |
| | **[AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#function-accessorymodequery)**([const](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise)[AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md) & ) =delete |
| [AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md) & | **[operator=](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#function-operator=)**([const](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise)[AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md) & ) =delete |
| virtual [void](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise) | **[cancel](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#function-cancel)**() override |

**Protected Attributes inherited from [aasdk::usb::AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md)**

|                | Name           |
| -------------- | -------------- |
| [boost::asio::io_service::strand](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise) | **[strand_](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#variable-strand-)**  |
| [IUSBEndpoint::Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer) | **[usbEndpoint_](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#variable-usbendpoint-)**  |
| [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) | **[data_](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#variable-data-)**  |
| [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[promise_](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#variable-promise-)**  |
| [constexpr](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise)[uint32_t](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise) | **[cTransferTimeoutMs](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#variable-ctransfertimeoutms)**  |
| [constexpr](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise)[uint32_t](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise) | **[USB_TYPE_VENDOR](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md#variable-usb-type-vendor)**  |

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
| virtual [void](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-promise) | **[cancel](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#function-cancel)**() =0 |


## Public Functions Documentation

### function AccessoryModeSendStringQuery

```cpp
AccessoryModeSendStringQuery(
    boost::asio::io_service & ioService,
    IUSBWrapper & usbWrapper,
    IUSBEndpoint::Pointer usbEndpoint,
    AccessoryModeSendStringType sendStringType,
    const std::string & queryValue
)
```


### function start

```cpp
virtual void start(
    Promise::Pointer promise
) override
```


**Reimplements**: [aasdk::usb::IAccessoryModeQuery::start](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#function-start)


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000