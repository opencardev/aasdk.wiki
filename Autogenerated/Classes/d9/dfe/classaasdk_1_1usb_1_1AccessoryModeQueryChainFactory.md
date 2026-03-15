---
title: aasdk::usb::AccessoryModeQueryChainFactory

---

# aasdk::usb::AccessoryModeQueryChainFactory






`#include <AccessoryModeQueryChainFactory.hpp>`

Inherits from [aasdk::usb::IAccessoryModeQueryChainFactory](/Classes/df/d50/classaasdk_1_1usb_1_1IAccessoryModeQueryChainFactory.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[AccessoryModeQueryChainFactory](/Classes/d9/dfe/classaasdk_1_1usb_1_1AccessoryModeQueryChainFactory.md#function-accessorymodequerychainfactory)**([IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md) & usbWrapper, boost::asio::io_service & ioService, [IAccessoryModeQueryFactory](/Classes/d2/d16/classaasdk_1_1usb_1_1IAccessoryModeQueryFactory.md) & queryFactory) |
| virtual [IAccessoryModeQueryChain::Pointer](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#using-pointer) | **[create](/Classes/d9/dfe/classaasdk_1_1usb_1_1AccessoryModeQueryChainFactory.md#function-create)**() override |

## Additional inherited members

**Public Functions inherited from [aasdk::usb::IAccessoryModeQueryChainFactory](/Classes/df/d50/classaasdk_1_1usb_1_1IAccessoryModeQueryChainFactory.md)**

|                | Name           |
| -------------- | -------------- |
| virtual | **[~IAccessoryModeQueryChainFactory](/Classes/df/d50/classaasdk_1_1usb_1_1IAccessoryModeQueryChainFactory.md#function-~iaccessorymodequerychainfactory)**() =default |


## Public Functions Documentation

### function AccessoryModeQueryChainFactory

```cpp
AccessoryModeQueryChainFactory(
    IUSBWrapper & usbWrapper,
    boost::asio::io_service & ioService,
    IAccessoryModeQueryFactory & queryFactory
)
```


### function create

```cpp
virtual IAccessoryModeQueryChain::Pointer create() override
```


**Reimplements**: [aasdk::usb::IAccessoryModeQueryChainFactory::create](/Classes/df/d50/classaasdk_1_1usb_1_1IAccessoryModeQueryChainFactory.md#function-create)


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000