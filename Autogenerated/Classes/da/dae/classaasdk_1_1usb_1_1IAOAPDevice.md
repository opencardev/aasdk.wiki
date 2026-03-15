---
title: aasdk::usb::IAOAPDevice

---

# aasdk::usb::IAOAPDevice






`#include <IAOAPDevice.hpp>`

Inherited by [aasdk::usb::AOAPDevice](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [IAOAPDevice](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md) > | **[Pointer](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#using-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IAOAPDevice](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#function-iaoapdevice)**() =default |
| virtual | **[~IAOAPDevice](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#function-~iaoapdevice)**() =default |
| virtual [IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md) & | **[getInEndpoint](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#function-getinendpoint)**() =0 |
| virtual [IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md) & | **[getOutEndpoint](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#function-getoutendpoint)**() =0 |

## Public Types Documentation

### using Pointer

```cpp
using aasdk::usb::IAOAPDevice::Pointer =  std::shared_ptr<IAOAPDevice>;
```


## Public Functions Documentation

### function IAOAPDevice

```cpp
IAOAPDevice() =default
```


### function ~IAOAPDevice

```cpp
virtual ~IAOAPDevice() =default
```


### function getInEndpoint

```cpp
virtual IUSBEndpoint & getInEndpoint() =0
```


**Reimplemented by**: [aasdk::usb::AOAPDevice::getInEndpoint](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md#function-getinendpoint)


### function getOutEndpoint

```cpp
virtual IUSBEndpoint & getOutEndpoint() =0
```


**Reimplemented by**: [aasdk::usb::AOAPDevice::getOutEndpoint](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md#function-getoutendpoint)


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000