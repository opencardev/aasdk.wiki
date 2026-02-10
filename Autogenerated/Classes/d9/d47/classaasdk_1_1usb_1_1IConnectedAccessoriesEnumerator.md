---
title: aasdk::usb::IConnectedAccessoriesEnumerator

---

# aasdk::usb::IConnectedAccessoriesEnumerator






`#include <IConnectedAccessoriesEnumerator.hpp>`

Inherited by [aasdk::usb::ConnectedAccessoriesEnumerator](/Classes/d8/de5/classaasdk_1_1usb_1_1ConnectedAccessoriesEnumerator.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [IConnectedAccessoriesEnumerator](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md) > | **[Pointer](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [bool](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#using-promise) > | **[Promise](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#using-promise)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual | **[~IConnectedAccessoriesEnumerator](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#function-~iconnectedaccessoriesenumerator)**() =default |
| virtual [void](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#using-promise) | **[enumerate](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#function-enumerate)**([Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual [void](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#using-promise) | **[cancel](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md#function-cancel)**() =0 |

## Public Types Documentation

### using Pointer

```cpp
using aasdk::usb::IConnectedAccessoriesEnumerator::Pointer =  std::shared_ptr<IConnectedAccessoriesEnumerator>;
```


### using Promise

```cpp
using aasdk::usb::IConnectedAccessoriesEnumerator::Promise =  io::Promise<bool>;
```


## Public Functions Documentation

### function ~IConnectedAccessoriesEnumerator

```cpp
virtual ~IConnectedAccessoriesEnumerator() =default
```


### function enumerate

```cpp
virtual void enumerate(
    Promise::Pointer promise
) =0
```


**Reimplemented by**: [aasdk::usb::ConnectedAccessoriesEnumerator::enumerate](/Classes/d8/de5/classaasdk_1_1usb_1_1ConnectedAccessoriesEnumerator.md#function-enumerate)


### function cancel

```cpp
virtual void cancel() =0
```


**Reimplemented by**: [aasdk::usb::ConnectedAccessoriesEnumerator::cancel](/Classes/d8/de5/classaasdk_1_1usb_1_1ConnectedAccessoriesEnumerator.md#function-cancel)


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000