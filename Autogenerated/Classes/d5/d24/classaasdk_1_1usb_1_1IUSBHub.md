---
title: aasdk::usb::IUSBHub
summary: Abstract interface for USB device discovery and hotplug handling. 

---

# aasdk::usb::IUSBHub



Abstract interface for USB device discovery and hotplug handling.  [More...](#detailed-description)


`#include <IUSBHub.hpp>`

Inherited by [aasdk::usb::USBHub](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [IUSBHub](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md) > | **[Pointer](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) > | **[Promise](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#using-promise)** <br>Promise type for device discovery: resolves with DeviceHandle when device found.  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IUSBHub](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-iusbhub)**() =default |
| virtual | **[~IUSBHub](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-~iusbhub)**() =default |
| virtual [void](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#using-promise) | **[start](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-start)**([Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0<br>Start monitoring for Android Auto compatible USB devices.  |
| virtual [void](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#using-promise) | **[cancel](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-cancel)**() =0<br>Cancel pending device discovery and reject outstanding promises.  |

## Detailed Description

```cpp
class aasdk::usb::IUSBHub;
```

Abstract interface for USB device discovery and hotplug handling. 

[IUSBHub](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md) manages USB device enumeration and hotplug detection. It continuously monitors connected devices and invokes callbacks when Android Auto compatible devices are attached or detached. Implementations interact with libusb to scan the USB bus and handle device lifecycle events.

Android Open Accessory Protocol (AOAP) devices:

* Vendor ID: 0x18D1 (Google)
* Product ID: 0x4EE1 (Accessory mode)
* After handshake, device may reboot into accessory mode

Typical flow (phone connects to accessory): T+0ms [USB device plugged in] T+50ms [IUSBHub](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md) detects vendor/product ID match T+60ms IUSBHub.start(promise) called by application T+100ms [libusb enumerates device] T+150ms DeviceHandle acquired, promise->resolve(handle) invoked T+200ms Application creates USBTransport with handle T+300ms [Android handshake begins]

Thread Safety: Callbacks (device discovered, detached) may be invoked from internal hotplug monitor thread. Safe to call [cancel()](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-cancel) from any thread.

Error Handling: If USB subsystem error occurs (no device found, timeout), promise is rejected with USB_HUB_ERROR or similar. Multiple [start()](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-start) calls can be queued; each resolves independently as devices are found. 

## Public Types Documentation

### using Pointer

```cpp
using aasdk::usb::IUSBHub::Pointer =  std::shared_ptr<IUSBHub>;
```


### using Promise

```cpp
using aasdk::usb::IUSBHub::Promise =  io::Promise<DeviceHandle>;
```

Promise type for device discovery: resolves with DeviceHandle when device found. 

## Public Functions Documentation

### function IUSBHub

```cpp
IUSBHub() =default
```


### function ~IUSBHub

```cpp
virtual ~IUSBHub() =default
```


### function start

```cpp
virtual void start(
    Promise::Pointer promise
) =0
```

Start monitoring for Android Auto compatible USB devices. 

**Parameters**: 

  * **promise** Promise to resolve with DeviceHandle when compatible device found


**Reimplemented by**: [aasdk::usb::USBHub::start](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md#function-start)


Asynchronously scans the USB bus for AOAP devices (Google vendor ID 0x18D1, product ID 0x4EE1) or devices that support accessory mode. Returns immediately; promise resolves when a compatible device is found or error occurs.

Multiple [start()](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-start) calls can be queued. Each resolves independently as devices are discovered. If a device is already connected, promise resolves quickly.


Promise lifecycle:

* resolve(DeviceHandle): Device acquired and ready for transport layer
* reject(error::Error): USB enumeration failed, timeout, or [cancel()](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-cancel) called 


### function cancel

```cpp
virtual void cancel() =0
```

Cancel pending device discovery and reject outstanding promises. 

**Reimplemented by**: [aasdk::usb::USBHub::cancel](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md#function-cancel)


Stops monitoring for new devices and rejects all pending [start()](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-start) promises with USB_HUB_CANCELLED. Safe to call multiple times (idempotent). After [cancel()](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-cancel), new [start()](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md#function-start) calls can begin new discovery. 


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000