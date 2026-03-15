---
title: aasdk::usb::IAccessoryModeQueryFactory

---

# aasdk::usb::IAccessoryModeQueryFactory






`#include <IAccessoryModeQueryFactory.hpp>`

Inherited by [aasdk::usb::AccessoryModeQueryFactory](/Classes/d4/d7e/classaasdk_1_1usb_1_1AccessoryModeQueryFactory.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IAccessoryModeQueryFactory](/Classes/d2/d16/classaasdk_1_1usb_1_1IAccessoryModeQueryFactory.md#function-iaccessorymodequeryfactory)**() =default |
| virtual | **[~IAccessoryModeQueryFactory](/Classes/d2/d16/classaasdk_1_1usb_1_1IAccessoryModeQueryFactory.md#function-~iaccessorymodequeryfactory)**() =default |
| virtual [IAccessoryModeQuery::Pointer](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md#using-pointer) | **[createQuery](/Classes/d2/d16/classaasdk_1_1usb_1_1IAccessoryModeQueryFactory.md#function-createquery)**([AccessoryModeQueryType](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#enum-accessorymodequerytype) queryType, [IUSBEndpoint::Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer) usbEndpoint) =0 |

## Public Functions Documentation

### function IAccessoryModeQueryFactory

```cpp
IAccessoryModeQueryFactory() =default
```


### function ~IAccessoryModeQueryFactory

```cpp
virtual ~IAccessoryModeQueryFactory() =default
```


### function createQuery

```cpp
virtual IAccessoryModeQuery::Pointer createQuery(
    AccessoryModeQueryType queryType,
    IUSBEndpoint::Pointer usbEndpoint
) =0
```


**Reimplemented by**: [aasdk::usb::AccessoryModeQueryFactory::createQuery](/Classes/d4/d7e/classaasdk_1_1usb_1_1AccessoryModeQueryFactory.md#function-createquery)


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000