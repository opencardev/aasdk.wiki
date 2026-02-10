---
title: aasdk::usb::USBWrapper

---

# aasdk::usb::USBWrapper






`#include <USBWrapper.hpp>`

Inherits from [aasdk::usb::IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[USBWrapper](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-usbwrapper)**(libusb_context * usbContext) |
| virtual int | **[releaseInterface](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-releaseinterface)**(const [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle, int interface_number) override |
| virtual libusb_device * | **[getDevice](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-getdevice)**(const [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle) override |
| virtual int | **[claimInterface](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-claiminterface)**(const [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle, int interface_number) override |
| virtual [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) | **[openDeviceWithVidPid](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-opendevicewithvidpid)**(uint16_t vendor_id, uint16_t product_id) override |
| virtual int | **[getConfigDescriptor](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-getconfigdescriptor)**(libusb_device * dev, uint8_t config_index, [ConfigDescriptorHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-configdescriptorhandle) & config_descriptor_handle) override |
| virtual void | **[fillBulkTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-fillbulktransfer)**(libusb_transfer * transfer, const [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle, unsigned char endpoint, unsigned char * buffer, int length, libusb_transfer_cb_fn callback, void * user_data, unsigned int timeout) override |
| virtual void | **[fillInterruptTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-fillinterrupttransfer)**(libusb_transfer * transfer, const [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle, unsigned char endpoint, unsigned char * buffer, int length, libusb_transfer_cb_fn callback, void * user_data, unsigned int timeout) override |
| virtual void | **[fillControlTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-fillcontroltransfer)**(libusb_transfer * transfer, const [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle, unsigned char * buffer, libusb_transfer_cb_fn callback, void * user_data, unsigned int timeout) override |
| virtual int | **[submitTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-submittransfer)**(libusb_transfer * transfer) override |
| virtual int | **[cancelTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-canceltransfer)**(libusb_transfer * transfer) override |
| virtual void | **[freeTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-freetransfer)**(libusb_transfer * transfer) override |
| virtual ssize_t | **[getDeviceList](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-getdevicelist)**([DeviceListHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicelisthandle) & handle) override |
| virtual int | **[open](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-open)**(libusb_device * dev, [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) & dev_handle) override |
| virtual void | **[fillControlSetup](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-fillcontrolsetup)**(unsigned char * buffer, uint8_t bmRequestType, uint8_t bRequest, uint16_t wValue, uint16_t wIndex, uint16_t wLength) override |
| virtual int | **[getDeviceDescriptor](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-getdevicedescriptor)**(libusb_device * dev, libusb_device_descriptor & desc) override |
| virtual void | **[handleEvents](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-handleevents)**() override |
| virtual [HotplugCallbackHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-hotplugcallbackhandle) | **[hotplugRegisterCallback](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-hotplugregistercallback)**(libusb_hotplug_event events, libusb_hotplug_flag flags, int vendor_id, int product_id, int dev_class, libusb_hotplug_callback_fn cb_fn, void * user_data) override |
| virtual libusb_transfer * | **[allocTransfer](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md#function-alloctransfer)**(int iso_packets) override |

## Additional inherited members

**Public Functions inherited from [aasdk::usb::IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md)**

|                | Name           |
| -------------- | -------------- |
| virtual | **[~IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-~iusbwrapper)**() =default |


## Public Functions Documentation

### function USBWrapper

```cpp
USBWrapper(
    libusb_context * usbContext
)
```


### function releaseInterface

```cpp
virtual int releaseInterface(
    const DeviceHandle & dev_handle,
    int interface_number
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::releaseInterface](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-releaseinterface)


### function getDevice

```cpp
virtual libusb_device * getDevice(
    const DeviceHandle & dev_handle
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::getDevice](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-getdevice)


### function claimInterface

```cpp
virtual int claimInterface(
    const DeviceHandle & dev_handle,
    int interface_number
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::claimInterface](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-claiminterface)


### function openDeviceWithVidPid

```cpp
virtual DeviceHandle openDeviceWithVidPid(
    uint16_t vendor_id,
    uint16_t product_id
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::openDeviceWithVidPid](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-opendevicewithvidpid)


### function getConfigDescriptor

```cpp
virtual int getConfigDescriptor(
    libusb_device * dev,
    uint8_t config_index,
    ConfigDescriptorHandle & config_descriptor_handle
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::getConfigDescriptor](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-getconfigdescriptor)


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
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::fillBulkTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-fillbulktransfer)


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
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::fillInterruptTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-fillinterrupttransfer)


### function fillControlTransfer

```cpp
virtual void fillControlTransfer(
    libusb_transfer * transfer,
    const DeviceHandle & dev_handle,
    unsigned char * buffer,
    libusb_transfer_cb_fn callback,
    void * user_data,
    unsigned int timeout
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::fillControlTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-fillcontroltransfer)


### function submitTransfer

```cpp
virtual int submitTransfer(
    libusb_transfer * transfer
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::submitTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-submittransfer)


### function cancelTransfer

```cpp
virtual int cancelTransfer(
    libusb_transfer * transfer
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::cancelTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-canceltransfer)


### function freeTransfer

```cpp
virtual void freeTransfer(
    libusb_transfer * transfer
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::freeTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-freetransfer)


### function getDeviceList

```cpp
virtual ssize_t getDeviceList(
    DeviceListHandle & handle
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::getDeviceList](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-getdevicelist)


### function open

```cpp
virtual int open(
    libusb_device * dev,
    DeviceHandle & dev_handle
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::open](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-open)


### function fillControlSetup

```cpp
virtual void fillControlSetup(
    unsigned char * buffer,
    uint8_t bmRequestType,
    uint8_t bRequest,
    uint16_t wValue,
    uint16_t wIndex,
    uint16_t wLength
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::fillControlSetup](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-fillcontrolsetup)


### function getDeviceDescriptor

```cpp
virtual int getDeviceDescriptor(
    libusb_device * dev,
    libusb_device_descriptor & desc
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::getDeviceDescriptor](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-getdevicedescriptor)


### function handleEvents

```cpp
virtual void handleEvents() override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::handleEvents](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-handleevents)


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
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::hotplugRegisterCallback](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-hotplugregistercallback)


### function allocTransfer

```cpp
virtual libusb_transfer * allocTransfer(
    int iso_packets
) override
```


**Reimplements**: [aasdk::usb::IUSBWrapper::allocTransfer](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md#function-alloctransfer)


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000