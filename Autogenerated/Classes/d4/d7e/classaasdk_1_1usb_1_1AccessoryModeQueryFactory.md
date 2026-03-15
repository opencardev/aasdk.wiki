---
title: aasdk::usb::AccessoryModeQueryFactory

---

# aasdk::usb::AccessoryModeQueryFactory






`#include <AccessoryModeQueryFactory.hpp>`

Inherits from [aasdk::usb::IAccessoryModeQueryFactory](/Classes/d2/d16/classaasdk_1_1usb_1_1IAccessoryModeQueryFactory.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[AccessoryModeQueryFactory](/Classes/d4/d7e/classaasdk_1_1usb_1_1AccessoryModeQueryFactory.md#function-accessorymodequeryfactory)**([usb::IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md) & usbWrapper, boost::asio::io_service & ioService) |
| virtual [IAccessoryModeQuery::Pointer](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-pointer) | **[createQuery](/Classes/d4/d7e/classaasdk_1_1usb_1_1AccessoryModeQueryFactory.md#function-createquery)**([AccessoryModeQueryType](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#enum-accessorymodequerytype) queryType, [IUSBEndpoint::Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer) usbEndpoint) override |

## Additional inherited members

**Public Functions inherited from [aasdk::usb::IAccessoryModeQueryFactory](/Classes/d2/d16/classaasdk_1_1usb_1_1IAccessoryModeQueryFactory.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IAccessoryModeQueryFactory](/Classes/d2/d16/classaasdk_1_1usb_1_1IAccessoryModeQueryFactory.md#function-iaccessorymodequeryfactory)**() =default |
| virtual | **[~IAccessoryModeQueryFactory](/Classes/d2/d16/classaasdk_1_1usb_1_1IAccessoryModeQueryFactory.md#function-~iaccessorymodequeryfactory)**() =default |


## Public Functions Documentation

### function AccessoryModeQueryFactory

```cpp
AccessoryModeQueryFactory(
    usb::IUSBWrapper & usbWrapper,
    boost::asio::io_service & ioService
)
```


### function createQuery

```cpp
virtual IAccessoryModeQuery::Pointer createQuery(
    AccessoryModeQueryType queryType,
    IUSBEndpoint::Pointer usbEndpoint
) override
```


**Reimplements**: [aasdk::usb::IAccessoryModeQueryFactory::createQuery](/Classes/d2/d16/classaasdk_1_1usb_1_1IAccessoryModeQueryFactory.md#function-createquery)


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000