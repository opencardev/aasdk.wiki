---
title: aasdk::usb::ut::ConnectedAccessoriesEnumeratorUnitTest

---

# aasdk::usb::ut::ConnectedAccessoriesEnumeratorUnitTest





Inherits from testing::Test

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[ConnectedAccessoriesEnumeratorUnitTest](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#function-connectedaccessoriesenumeratorunittest)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service | **[ioService_](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#variable-ioservice-)**  |
| USBWrapperMock | **[usbWrapperMock_](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#variable-usbwrappermock-)**  |
| AccessoryModeQueryChainFactoryMock | **[queryChainFactoryMock_](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#variable-querychainfactorymock-)**  |
| AccessoryModeQueryChainMock | **[queryChainMock_](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#variable-querychainmock-)**  |
| [IAccessoryModeQueryChain::Pointer](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md#using-pointer) | **[queryChain_](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#variable-querychain-)**  |
| [DeviceList](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicelist) | **[deviceList_](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#variable-devicelist-)**  |
| [DeviceListHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicelisthandle) | **[deviceListHandle_](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#variable-devicelisthandle-)**  |
| libusb_device * | **[device_](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#variable-device-)**  |
| USBWrapperMock::DummyDeviceHandle | **[dummyDeviceHandle_](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#variable-dummydevicehandle-)**  |
| [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) | **[deviceHandle_](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#variable-devicehandle-)**  |
| ConnectedAccessoriesEnumeratorPromiseHandlerMock | **[promiseHandlerMock_](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#variable-promisehandlermock-)**  |
| [IConnectedAccessoriesEnumerator::Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[promise_](/Classes/d3/d31/classaasdk_1_1usb_1_1ut_1_1ConnectedAccessoriesEnumeratorUnitTest.md#variable-promise-)**  |

## Protected Functions Documentation

### function ConnectedAccessoriesEnumeratorUnitTest

```cpp
inline ConnectedAccessoriesEnumeratorUnitTest()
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


### variable deviceList_

```cpp
DeviceList deviceList_;
```


### variable deviceListHandle_

```cpp
DeviceListHandle deviceListHandle_;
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
ConnectedAccessoriesEnumeratorPromiseHandlerMock promiseHandlerMock_;
```


### variable promise_

```cpp
IConnectedAccessoriesEnumerator::Promise::Pointer promise_;
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000