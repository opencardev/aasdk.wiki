---
title: aasdk::usb::ut::USBHubUnitTest

---

# aasdk::usb::ut::USBHubUnitTest





Inherits from testing::Test

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[USBHubUnitTest](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#function-usbhubunittest)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service | **[ioService_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-ioservice-)**  |
| USBWrapperMock | **[usbWrapperMock_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-usbwrappermock-)**  |
| AccessoryModeQueryChainFactoryMock | **[queryChainFactoryMock_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-querychainfactorymock-)**  |
| AccessoryModeQueryChainMock | **[queryChainMock_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-querychainmock-)**  |
| [IAccessoryModeQueryChain::Pointer](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#using-pointer) | **[queryChain_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-querychain-)**  |
| libusb_device * | **[device_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-device-)**  |
| USBWrapperMock::DummyDeviceHandle | **[dummyDeviceHandle_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-dummydevicehandle-)**  |
| [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) | **[deviceHandle_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-devicehandle-)**  |
| USBHubPromiseHandlerMock | **[promiseHandlerMock_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-promisehandlermock-)**  |
| [IUSBHub::Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[promise_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-promise-)**  |
| libusb_hotplug_callback_handle | **[rawHotplugCallbacHandle_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-rawhotplugcallbachandle-)**  |
| [HotplugCallbackHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-hotplugcallbackhandle) | **[hotplugCallbackHandle_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-hotplugcallbackhandle-)**  |
| libusb_hotplug_callback_fn | **[hotplugCallback_](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-hotplugcallback-)**  |
| constexpr uint16_t | **[cGoogleVendorId](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-cgooglevendorid)**  |
| constexpr uint16_t | **[cAOAPId](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-caoapid)**  |
| constexpr uint16_t | **[cAOAPWithAdbId](/Classes/d4/dd9/classaasdk_1_1usb_1_1ut_1_1USBHubUnitTest.md#variable-caoapwithadbid)**  |

## Protected Functions Documentation

### function USBHubUnitTest

```cpp
inline USBHubUnitTest()
```


## Protected Attributes Documentation

### variable ioService_

```cpp
boost::asio::io_service ioService_;
```


### variable usbWrapperMock_

```cpp
USBWrapperMock usbWrapperMock_;
```


### variable queryChainFactoryMock_

```cpp
AccessoryModeQueryChainFactoryMock queryChainFactoryMock_;
```


### variable queryChainMock_

```cpp
AccessoryModeQueryChainMock queryChainMock_;
```


### variable queryChain_

```cpp
IAccessoryModeQueryChain::Pointer queryChain_;
```


### variable device_

```cpp
libusb_device * device_;
```


### variable dummyDeviceHandle_

```cpp
USBWrapperMock::DummyDeviceHandle dummyDeviceHandle_;
```


### variable deviceHandle_

```cpp
DeviceHandle deviceHandle_;
```


### variable promiseHandlerMock_

```cpp
USBHubPromiseHandlerMock promiseHandlerMock_;
```


### variable promise_

```cpp
IUSBHub::Promise::Pointer promise_;
```


### variable rawHotplugCallbacHandle_

```cpp
libusb_hotplug_callback_handle rawHotplugCallbacHandle_;
```


### variable hotplugCallbackHandle_

```cpp
HotplugCallbackHandle hotplugCallbackHandle_;
```


### variable hotplugCallback_

```cpp
libusb_hotplug_callback_fn hotplugCallback_;
```


### variable cGoogleVendorId

```cpp
static constexpr uint16_t cGoogleVendorId = 0x18D1;
```


### variable cAOAPId

```cpp
static constexpr uint16_t cAOAPId = 0x2D00;
```


### variable cAOAPWithAdbId

```cpp
static constexpr uint16_t cAOAPWithAdbId = 0x2D01;
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000