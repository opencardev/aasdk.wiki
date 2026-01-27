---
title: aasdk::usb::USBEndpoint

---

# aasdk::usb::USBEndpoint






`#include <USBEndpoint.hpp>`

Inherits from [aasdk::usb::IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md), std::enable_shared_from_this< USBEndpoint >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[USBEndpoint](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-usbendpoint)**([IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md) & usbWrapper, [boost::asio::io_service](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise) & ioService, [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) handle, [uint8_t](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) endpointAddress =0x00) |
| | **[USBEndpoint](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-usbendpoint)**([const](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise)[USBEndpoint](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md) & ) =delete |
| [USBEndpoint](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md) & | **[operator=](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-operator=)**([const](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise)[USBEndpoint](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md) & ) =delete |
| virtual [void](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) | **[controlTransfer](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-controltransfer)**([common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) buffer, [uint32_t](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) timeout, [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| virtual [void](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) | **[bulkTransfer](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-bulktransfer)**([common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) buffer, [uint32_t](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) timeout, [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| virtual [void](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) | **[interruptTransfer](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-interrupttransfer)**([common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) buffer, [uint32_t](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) timeout, [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| virtual [uint8_t](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) | **[getAddress](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-getaddress)**() override |
| virtual [void](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) | **[cancelTransfers](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-canceltransfers)**() override |
| virtual [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) | **[getDeviceHandle](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-getdevicehandle)**() const override |

## Additional inherited members

**Public Types inherited from [aasdk::usb::IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md)**

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md) > | **[Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [size_t](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) > | **[Promise](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise)**  |

**Public Functions inherited from [aasdk::usb::IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-iusbendpoint)**() =default |
| virtual | **[~IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-~iusbendpoint)**() =default |


## Public Functions Documentation

### function USBEndpoint

```cpp
USBEndpoint(
    IUSBWrapper & usbWrapper,
    boost::asio::io_service & ioService,
    DeviceHandle handle,
    uint8_t endpointAddress =0x00
)
```


### function USBEndpoint

```cpp
USBEndpoint(
    constUSBEndpoint & 
) =delete
```


### function operator=

```cpp
USBEndpoint & operator=(
    constUSBEndpoint & 
) =delete
```


### function controlTransfer

```cpp
virtual void controlTransfer(
    common::DataBuffer buffer,
    uint32_t timeout,
    Promise::Pointer promise
) override
```


**Reimplements**: [aasdk::usb::IUSBEndpoint::controlTransfer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-controltransfer)


### function bulkTransfer

```cpp
virtual void bulkTransfer(
    common::DataBuffer buffer,
    uint32_t timeout,
    Promise::Pointer promise
) override
```


**Reimplements**: [aasdk::usb::IUSBEndpoint::bulkTransfer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-bulktransfer)


### function interruptTransfer

```cpp
virtual void interruptTransfer(
    common::DataBuffer buffer,
    uint32_t timeout,
    Promise::Pointer promise
) override
```


**Reimplements**: [aasdk::usb::IUSBEndpoint::interruptTransfer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-interrupttransfer)


### function getAddress

```cpp
virtual uint8_t getAddress() override
```


**Reimplements**: [aasdk::usb::IUSBEndpoint::getAddress](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-getaddress)


### function cancelTransfers

```cpp
virtual void cancelTransfers() override
```


**Reimplements**: [aasdk::usb::IUSBEndpoint::cancelTransfers](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-canceltransfers)


### function getDeviceHandle

```cpp
virtual DeviceHandle getDeviceHandle() const override
```


**Reimplements**: [aasdk::usb::IUSBEndpoint::getDeviceHandle](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-getdevicehandle)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000