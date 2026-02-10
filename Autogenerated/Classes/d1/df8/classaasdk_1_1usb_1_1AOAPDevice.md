---
title: aasdk::usb::AOAPDevice

---

# aasdk::usb::AOAPDevice






`#include <AOAPDevice.hpp>`

Inherits from [aasdk::usb::IAOAPDevice](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[AOAPDevice](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md#function-aoapdevice)**([IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md) & usbWrapper, boost::asio::io_service & ioService, [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) handle, const libusb_interface_descriptor * interfaceDescriptor) |
| | **[~AOAPDevice](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md#function-~aoapdevice)**() override |
| | **[AOAPDevice](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md#function-aoapdevice)**(const [AOAPDevice](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md) & ) =delete |
| [AOAPDevice](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md) & | **[operator=](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md#function-operator=)**(const [AOAPDevice](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md) & ) =delete |
| virtual [IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md) & | **[getInEndpoint](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md#function-getinendpoint)**() override |
| virtual [IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md) & | **[getOutEndpoint](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md#function-getoutendpoint)**() override |
| [IAOAPDevice::Pointer](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#using-pointer) | **[create](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md#function-create)**([IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md) & usbWrapper, boost::asio::io_service & ioService, [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) handle) |

## Additional inherited members

**Public Types inherited from [aasdk::usb::IAOAPDevice](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md)**

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [IAOAPDevice](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md) > | **[Pointer](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#using-pointer)**  |

**Public Functions inherited from [aasdk::usb::IAOAPDevice](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IAOAPDevice](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#function-iaoapdevice)**() =default |
| virtual | **[~IAOAPDevice](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#function-~iaoapdevice)**() =default |


## Public Functions Documentation

### function AOAPDevice

```cpp
AOAPDevice(
    IUSBWrapper & usbWrapper,
    boost::asio::io_service & ioService,
    DeviceHandle handle,
    const libusb_interface_descriptor * interfaceDescriptor
)
```


### function ~AOAPDevice

```cpp
~AOAPDevice() override
```


### function AOAPDevice

```cpp
AOAPDevice(
    const AOAPDevice & 
) =delete
```


### function operator=

```cpp
AOAPDevice & operator=(
    const AOAPDevice & 
) =delete
```


### function getInEndpoint

```cpp
virtual IUSBEndpoint & getInEndpoint() override
```


**Reimplements**: [aasdk::usb::IAOAPDevice::getInEndpoint](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#function-getinendpoint)


### function getOutEndpoint

```cpp
virtual IUSBEndpoint & getOutEndpoint() override
```


**Reimplements**: [aasdk::usb::IAOAPDevice::getOutEndpoint](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#function-getoutendpoint)


### function create

```cpp
static IAOAPDevice::Pointer create(
    IUSBWrapper & usbWrapper,
    boost::asio::io_service & ioService,
    DeviceHandle handle
)
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000