---
title: aasdk::usb::IUSBWrapper

---

# aasdk::usb::IUSBWrapper






`#include <IUSBWrapper.hpp>`

Inherited by [aasdk::usb::USBWrapper](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual | **[~IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-~iusbwrapper)**() =default |
| virtual int | **[releaseInterface](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-releaseinterface)**(const [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle, int interface_number) =0 |
| virtual libusb_device * | **[getDevice](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-getdevice)**(const [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle) =0 |
| virtual int | **[claimInterface](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-claiminterface)**(const [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle, int interface_number) =0 |
| virtual [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) | **[openDeviceWithVidPid](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-opendevicewithvidpid)**(uint16_t vendor_id, uint16_t product_id) =0 |
| virtual int | **[getConfigDescriptor](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-getconfigdescriptor)**(libusb_device * dev, uint8_t config_index, [ConfigDescriptorHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-configdescriptorhandle) & config_descriptor_handle) =0 |
| virtual void | **[fillBulkTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-fillbulktransfer)**(libusb_transfer * transfer, const [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle, unsigned char endpoint, unsigned char * buffer, int length, libusb_transfer_cb_fn callback, void * user_data, unsigned int timeout) =0 |
| virtual void | **[fillInterruptTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-fillinterrupttransfer)**(libusb_transfer * transfer, const [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle, unsigned char endpoint, unsigned char * buffer, int length, libusb_transfer_cb_fn callback, void * user_data, unsigned int timeout) =0 |
| virtual void | **[fillControlTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-fillcontroltransfer)**(libusb_transfer * transfer, const [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle, unsigned char * buffer, libusb_transfer_cb_fn callback, void * user_data, unsigned int timeout) =0 |
| virtual int | **[submitTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-submittransfer)**(libusb_transfer * transfer) =0 |
| virtual int | **[cancelTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-canceltransfer)**(libusb_transfer * transfer) =0 |
| virtual void | **[freeTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-freetransfer)**(libusb_transfer * transfer) =0 |
| virtual ssize_t | **[getDeviceList](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-getdevicelist)**([DeviceListHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicelisthandle) & handle) =0 |
| virtual int | **[open](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-open)**(libusb_device * dev, [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle) =0 |
| virtual void | **[fillControlSetup](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-fillcontrolsetup)**(unsigned char * buffer, uint8_t bmRequestType, uint8_t bRequest, uint16_t wValue, uint16_t wIndex, uint16_t wLength) =0 |
| virtual int | **[getDeviceDescriptor](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-getdevicedescriptor)**(libusb_device * dev, libusb_device_descriptor & desc) =0 |
| virtual void | **[handleEvents](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-handleevents)**() =0 |
| virtual [HotplugCallbackHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-hotplugcallbackhandle) | **[hotplugRegisterCallback](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-hotplugregistercallback)**(libusb_hotplug_event events, libusb_hotplug_flag flags, int vendor_id, int product_id, int dev_class, libusb_hotplug_callback_fn cb_fn, void * user_data) =0 |
| virtual libusb_transfer * | **[allocTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-alloctransfer)**(int iso_packets) =0 |

## Public Functions Documentation

### function ~IUSBWrapper

```cpp
virtual ~IUSBWrapper() =default
```


### function releaseInterface

```cpp
virtual int releaseInterface(
    const DeviceHandle & dev_handle,
    int interface_number
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::releaseInterface](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-releaseinterface)


### function getDevice

```cpp
virtual libusb_device * getDevice(
    const DeviceHandle & dev_handle
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::getDevice](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-getdevice)


### function claimInterface

```cpp
virtual int claimInterface(
    const DeviceHandle & dev_handle,
    int interface_number
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::claimInterface](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-claiminterface)


### function openDeviceWithVidPid

```cpp
virtual DeviceHandle openDeviceWithVidPid(
    uint16_t vendor_id,
    uint16_t product_id
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::openDeviceWithVidPid](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-opendevicewithvidpid)


### function getConfigDescriptor

```cpp
virtual int getConfigDescriptor(
    libusb_device * dev,
    uint8_t config_index,
    ConfigDescriptorHandle & config_descriptor_handle
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::getConfigDescriptor](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-getconfigdescriptor)


### function fillBulkTransfer

```cpp
virtual void fillBulkTransfer(
    libusb_transfer * transfer,
    const DeviceHandle & dev_handle,
    unsigned char endpoint,
    unsigned char * buffer,
    int length,
    libusb_transfer_cb_fn callback,
    void * user_data,
    unsigned int timeout
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::fillBulkTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-fillbulktransfer)


### function fillInterruptTransfer

```cpp
virtual void fillInterruptTransfer(
    libusb_transfer * transfer,
    const DeviceHandle & dev_handle,
    unsigned char endpoint,
    unsigned char * buffer,
    int length,
    libusb_transfer_cb_fn callback,
    void * user_data,
    unsigned int timeout
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::fillInterruptTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-fillinterrupttransfer)


### function fillControlTransfer

```cpp
virtual void fillControlTransfer(
    libusb_transfer * transfer,
    const DeviceHandle & dev_handle,
    unsigned char * buffer,
    libusb_transfer_cb_fn callback,
    void * user_data,
    unsigned int timeout
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::fillControlTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-fillcontroltransfer)


### function submitTransfer

```cpp
virtual int submitTransfer(
    libusb_transfer * transfer
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::submitTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-submittransfer)


### function cancelTransfer

```cpp
virtual int cancelTransfer(
    libusb_transfer * transfer
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::cancelTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-canceltransfer)


### function freeTransfer

```cpp
virtual void freeTransfer(
    libusb_transfer * transfer
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::freeTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-freetransfer)


### function getDeviceList

```cpp
virtual ssize_t getDeviceList(
    DeviceListHandle & handle
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::getDeviceList](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-getdevicelist)


### function open

```cpp
virtual int open(
    libusb_device * dev,
    DeviceHandle & dev_handle
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::open](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-open)


### function fillControlSetup

```cpp
virtual void fillControlSetup(
    unsigned char * buffer,
    uint8_t bmRequestType,
    uint8_t bRequest,
    uint16_t wValue,
    uint16_t wIndex,
    uint16_t wLength
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::fillControlSetup](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-fillcontrolsetup)


### function getDeviceDescriptor

```cpp
virtual int getDeviceDescriptor(
    libusb_device * dev,
    libusb_device_descriptor & desc
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::getDeviceDescriptor](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-getdevicedescriptor)


### function handleEvents

```cpp
virtual void handleEvents() =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::handleEvents](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-handleevents)


### function hotplugRegisterCallback

```cpp
virtual HotplugCallbackHandle hotplugRegisterCallback(
    libusb_hotplug_event events,
    libusb_hotplug_flag flags,
    int vendor_id,
    int product_id,
    int dev_class,
    libusb_hotplug_callback_fn cb_fn,
    void * user_data
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::hotplugRegisterCallback](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-hotplugregistercallback)


### function allocTransfer

```cpp
virtual libusb_transfer * allocTransfer(
    int iso_packets
) =0
```


**Reimplemented by**: [aasdk::usb::USBWrapper::allocTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-alloctransfer)


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000