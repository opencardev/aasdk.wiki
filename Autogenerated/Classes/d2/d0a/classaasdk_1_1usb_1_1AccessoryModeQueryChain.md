---
title: aasdk::usb::AccessoryModeQueryChain

---

# aasdk::usb::AccessoryModeQueryChain






`#include <AccessoryModeQueryChain.hpp>`

Inherits from [aasdk::usb::IAccessoryModeQueryChain](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md), std::enable_shared_from_this< AccessoryModeQueryChain >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[AccessoryModeQueryChain](/Classes/d2/d0a/classaasdk_1_1usb_1_1AccessoryModeQueryChain.md#function-accessorymodequerychain)**([IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md) & usbWrapper, boost::asio::io_service & ioService, [IAccessoryModeQueryFactory](/Classes/d2/d16/classaasdk_1_1usb_1_1IAccessoryModeQueryFactory.md) & queryFactory) |
| | **[AccessoryModeQueryChain](/Classes/d2/d0a/classaasdk_1_1usb_1_1AccessoryModeQueryChain.md#function-accessorymodequerychain)**(const [AccessoryModeQueryChain](/Classes/d2/d0a/classaasdk_1_1usb_1_1AccessoryModeQueryChain.md) & ) =delete |
| [AccessoryModeQueryChain](/Classes/d2/d0a/classaasdk_1_1usb_1_1AccessoryModeQueryChain.md) & | **[operator=](/Classes/d2/d0a/classaasdk_1_1usb_1_1AccessoryModeQueryChain.md#function-operator=)**(const [AccessoryModeQueryChain](/Classes/d2/d0a/classaasdk_1_1usb_1_1AccessoryModeQueryChain.md) & ) =delete |
| virtual void | **[start](/Classes/d2/d0a/classaasdk_1_1usb_1_1AccessoryModeQueryChain.md#function-start)**([DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) handle, [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| virtual void | **[cancel](/Classes/d2/d0a/classaasdk_1_1usb_1_1AccessoryModeQueryChain.md#function-cancel)**() override |

## Additional inherited members

**Public Types inherited from [aasdk::usb::IAccessoryModeQueryChain](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md)**

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [IAccessoryModeQueryChain](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md) > | **[Pointer](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) > | **[Promise](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#using-promise)**  |

**Public Functions inherited from [aasdk::usb::IAccessoryModeQueryChain](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IAccessoryModeQueryChain](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#function-iaccessorymodequerychain)**() =default |
| virtual | **[~IAccessoryModeQueryChain](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#function-~iaccessorymodequerychain)**() =default |


## Public Functions Documentation

### function AccessoryModeQueryChain

```cpp
AccessoryModeQueryChain(
    IUSBWrapper & usbWrapper,
    boost::asio::io_service & ioService,
    IAccessoryModeQueryFactory & queryFactory
)
```


### function AccessoryModeQueryChain

```cpp
AccessoryModeQueryChain(
    const AccessoryModeQueryChain & 
) =delete
```


### function operator=

```cpp
AccessoryModeQueryChain & operator=(
    const AccessoryModeQueryChain & 
) =delete
```


### function start

```cpp
virtual void start(
    DeviceHandle handle,
    Promise::Pointer promise
) override
```


**Reimplements**: [aasdk::usb::IAccessoryModeQueryChain::start](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#function-start)


### function cancel

```cpp
virtual void cancel() override
```


**Reimplements**: [aasdk::usb::IAccessoryModeQueryChain::cancel](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#function-cancel)


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000