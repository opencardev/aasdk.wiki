---
title: aasdk::usb::USBHub

---

# aasdk::usb::USBHub






`#include <USBHub.hpp>`

Inherits from [aasdk::usb::IUSBHub](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md), std::enable_shared_from_this< USBHub >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[USBHub](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md#function-usbhub)**([IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md) & usbWrapper, [boost::asio::io_service](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise) & ioService, [IAccessoryModeQueryChainFactory](/Classes/df/d50/classaasdk_1_1usb_1_1IAccessoryModeQueryChainFactory.md) & queryChainFactory) |
| | **[USBHub](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md#function-usbhub)**([const](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#using-promise)[USBHub](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md) & ) =delete |
| [USBHub](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md) & | **[operator=](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md#function-operator=)**([const](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#using-promise)[USBHub](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md) & ) =delete |
| virtual [void](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#using-promise) | **[start](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md#function-start)**([Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override<br>Start monitoring for Android Auto compatible USB devices.  |
| virtual [void](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#using-promise) | **[cancel](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md#function-cancel)**() override<br>Cancel pending device discovery and reject outstanding promises.  |

## Additional inherited members

**Public Types inherited from [aasdk::usb::IUSBHub](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md)**

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [IUSBHub](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md) > | **[Pointer](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) > | **[Promise](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#using-promise)** <br>Promise type for device discovery: resolves with DeviceHandle when device found.  |

**Public Functions inherited from [aasdk::usb::IUSBHub](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IUSBHub](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-iusbhub)**() =default |
| virtual | **[~IUSBHub](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-~iusbhub)**() =default |


## Public Functions Documentation

### function USBHub

```cpp
USBHub(
    IUSBWrapper & usbWrapper,
    boost::asio::io_service & ioService,
    IAccessoryModeQueryChainFactory & queryChainFactory
)
```


### function USBHub

```cpp
USBHub(
    constUSBHub & 
) =delete
```


### function operator=

```cpp
USBHub & operator=(
    constUSBHub & 
) =delete
```


### function start

```cpp
virtual void start(
    Promise::Pointer promise
) override
```

Start monitoring for Android Auto compatible USB devices. 

**Parameters**: 

  * **promise** Promise to resolve with DeviceHandle when compatible device found


**Reimplements**: [aasdk::usb::IUSBHub::start](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-start)


Asynchronously scans the USB bus for AOAP devices (Google vendor ID 0x18D1, product ID 0x4EE1) or devices that support accessory mode. Returns immediately; promise resolves when a compatible device is found or error occurs.

Multiple [start()](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md#function-start) calls can be queued. Each resolves independently as devices are discovered. If a device is already connected, promise resolves quickly.


Promise lifecycle:

* resolve(DeviceHandle): Device acquired and ready for transport layer
* reject(error::Error): USB enumeration failed, timeout, or [cancel()](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md#function-cancel) called 


### function cancel

```cpp
virtual void cancel() override
```

Cancel pending device discovery and reject outstanding promises. 

**Reimplements**: [aasdk::usb::IUSBHub::cancel](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-cancel)


Stops monitoring for new devices and rejects all pending [start()](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md#function-start) promises with USB_HUB_CANCELLED. Safe to call multiple times (idempotent). After [cancel()](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md#function-cancel), new [start()](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md#function-start) calls can begin new discovery. 


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000