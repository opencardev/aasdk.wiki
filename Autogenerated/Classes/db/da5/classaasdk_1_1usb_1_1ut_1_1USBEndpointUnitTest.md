---
title: aasdk::usb::ut::USBEndpointUnitTest

---

# aasdk::usb::ut::USBEndpointUnitTest





Inherits from testing::Test

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[USBEndpointUnitTest](/Classes/db/da5/classaasdk_1_1usb_1_1ut_1_1USBEndpointUnitTest.md#function-usbendpointunittest)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| USBWrapperMock | **[usbWrapperMock_](/Classes/db/da5/classaasdk_1_1usb_1_1ut_1_1USBEndpointUnitTest.md#variable-usbwrappermock-)**  |
| boost::asio::io_service | **[ioService_](/Classes/db/da5/classaasdk_1_1usb_1_1ut_1_1USBEndpointUnitTest.md#variable-ioservice-)**  |
| USBWrapperMock::DummyDeviceHandle | **[dummyDeviceHandle_](/Classes/db/da5/classaasdk_1_1usb_1_1ut_1_1USBEndpointUnitTest.md#variable-dummydevicehandle-)**  |
| [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) | **[deviceHandle_](/Classes/db/da5/classaasdk_1_1usb_1_1ut_1_1USBEndpointUnitTest.md#variable-devicehandle-)**  |
| USBEndpointPromiseHandlerMock | **[promiseHandlerMock_](/Classes/db/da5/classaasdk_1_1usb_1_1ut_1_1USBEndpointUnitTest.md#variable-promisehandlermock-)**  |
| [IUSBEndpoint::Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[promise_](/Classes/db/da5/classaasdk_1_1usb_1_1ut_1_1USBEndpointUnitTest.md#variable-promise-)**  |

## Protected Functions Documentation

### function USBEndpointUnitTest

```cpp
inline USBEndpointUnitTest()
```


## Protected Attributes Documentation

### variable usbWrapperMock_

```cpp
USBWrapperMock usbWrapperMock_;
```


### variable ioService_

```cpp
boost::asio::io_service ioService_;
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
USBEndpointPromiseHandlerMock promiseHandlerMock_;
```


### variable promise_

```cpp
IUSBEndpoint::Promise::Pointer promise_;
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000