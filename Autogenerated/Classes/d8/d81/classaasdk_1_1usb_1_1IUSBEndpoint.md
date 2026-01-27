---
title: aasdk::usb::IUSBEndpoint

---

# aasdk::usb::IUSBEndpoint






`#include <IUSBEndpoint.hpp>`

Inherited by [aasdk::usb::USBEndpoint](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md) > | **[Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [size_t](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) > | **[Promise](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-iusbendpoint)**() =default |
| virtual | **[~IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-~iusbendpoint)**() =default |
| virtual [uint8_t](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) | **[getAddress](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-getaddress)**() =0 |
| virtual [void](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) | **[controlTransfer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-controltransfer)**([common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) buffer, [uint32_t](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) timeout, [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual [void](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) | **[bulkTransfer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-bulktransfer)**([common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) buffer, [uint32_t](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) timeout, [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual [void](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) | **[interruptTransfer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-interrupttransfer)**([common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) buffer, [uint32_t](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) timeout, [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual [void](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-promise) | **[cancelTransfers](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-canceltransfers)**() =0 |
| virtual [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) | **[getDeviceHandle](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#function-getdevicehandle)**() const =0 |

## Public Types Documentation

### using Pointer

```cpp
using aasdk::usb::IUSBEndpoint::Pointer =  std::shared_ptr<IUSBEndpoint>;
```


### using Promise

```cpp
using aasdk::usb::IUSBEndpoint::Promise =  io::Promise<size_t>;
```


## Public Functions Documentation

### function IUSBEndpoint

```cpp
IUSBEndpoint() =default
```


### function ~IUSBEndpoint

```cpp
virtual ~IUSBEndpoint() =default
```


### function getAddress

```cpp
virtual uint8_t getAddress() =0
```


**Reimplemented by**: [aasdk::usb::USBEndpoint::getAddress](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-getaddress)


### function controlTransfer

```cpp
virtual void controlTransfer(
    common::DataBuffer buffer,
    uint32_t timeout,
    Promise::Pointer promise
) =0
```


**Reimplemented by**: [aasdk::usb::USBEndpoint::controlTransfer](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-controltransfer)


### function bulkTransfer

```cpp
virtual void bulkTransfer(
    common::DataBuffer buffer,
    uint32_t timeout,
    Promise::Pointer promise
) =0
```


**Reimplemented by**: [aasdk::usb::USBEndpoint::bulkTransfer](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-bulktransfer)


### function interruptTransfer

```cpp
virtual void interruptTransfer(
    common::DataBuffer buffer,
    uint32_t timeout,
    Promise::Pointer promise
) =0
```


**Reimplemented by**: [aasdk::usb::USBEndpoint::interruptTransfer](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-interrupttransfer)


### function cancelTransfers

```cpp
virtual void cancelTransfers() =0
```


**Reimplemented by**: [aasdk::usb::USBEndpoint::cancelTransfers](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-canceltransfers)


### function getDeviceHandle

```cpp
virtual DeviceHandle getDeviceHandle() const =0
```


**Reimplemented by**: [aasdk::usb::USBEndpoint::getDeviceHandle](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md#function-getdevicehandle)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000