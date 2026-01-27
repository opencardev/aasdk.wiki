---
title: aasdk::usb::ConnectedAccessoriesEnumerator

---

# aasdk::usb::ConnectedAccessoriesEnumerator






`#include <ConnectedAccessoriesEnumerator.hpp>`

Inherits from [aasdk::usb::IConnectedAccessoriesEnumerator](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md), std::enable_shared_from_this< ConnectedAccessoriesEnumerator >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ConnectedAccessoriesEnumerator](/Classes/d8/de5/classaasdk_1_1usb_1_1ConnectedAccessoriesEnumerator.md#function-connectedaccessoriesenumerator)**([IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md) & usbWrapper, [boost::asio::io_service](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise) & ioService, [IAccessoryModeQueryChainFactory](/Classes/df/d50/classaasdk_1_1usb_1_1IAccessoryModeQueryChainFactory.md) & queryChainFactory) |
| virtual [void](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#using-promise) | **[enumerate](/Classes/d8/de5/classaasdk_1_1usb_1_1ConnectedAccessoriesEnumerator.md#function-enumerate)**([Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| virtual [void](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#using-promise) | **[cancel](/Classes/d8/de5/classaasdk_1_1usb_1_1ConnectedAccessoriesEnumerator.md#function-cancel)**() override |

## Additional inherited members

**Public Types inherited from [aasdk::usb::IConnectedAccessoriesEnumerator](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md)**

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [IConnectedAccessoriesEnumerator](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md) > | **[Pointer](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [bool](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#using-promise) > | **[Promise](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#using-promise)**  |

**Public Functions inherited from [aasdk::usb::IConnectedAccessoriesEnumerator](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md)**

|                | Name           |
| -------------- | -------------- |
| virtual | **[~IConnectedAccessoriesEnumerator](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#function-~iconnectedaccessoriesenumerator)**() =default |


## Public Functions Documentation

### function ConnectedAccessoriesEnumerator

```cpp
ConnectedAccessoriesEnumerator(
    IUSBWrapper & usbWrapper,
    boost::asio::io_service & ioService,
    IAccessoryModeQueryChainFactory & queryChainFactory
)
```


### function enumerate

```cpp
virtual void enumerate(
    Promise::Pointer promise
) override
```


**Reimplements**: [aasdk::usb::IConnectedAccessoriesEnumerator::enumerate](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#function-enumerate)


### function cancel

```cpp
virtual void cancel() override
```


**Reimplements**: [aasdk::usb::IConnectedAccessoriesEnumerator::cancel](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#function-cancel)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000