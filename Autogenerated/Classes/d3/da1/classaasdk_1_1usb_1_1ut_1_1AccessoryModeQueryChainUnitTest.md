---
title: aasdk::usb::ut::AccessoryModeQueryChainUnitTest

---

# aasdk::usb::ut::AccessoryModeQueryChainUnitTest





Inherits from testing::Test

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[AccessoryModeQueryChainUnitTest](/Classes/d3/da1/classaasdk_1_1usb_1_1ut_1_1AccessoryModeQueryChainUnitTest.md#function-accessorymodequerychainunittest)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service | **[ioService_](/Classes/d3/da1/classaasdk_1_1usb_1_1ut_1_1AccessoryModeQueryChainUnitTest.md#variable-ioservice-)**  |
| USBWrapperMock | **[usbWrapperMock_](/Classes/d3/da1/classaasdk_1_1usb_1_1ut_1_1AccessoryModeQueryChainUnitTest.md#variable-usbwrappermock-)**  |
| AccessoryModeQueryFactoryMock | **[queryFactoryMock_](/Classes/d3/da1/classaasdk_1_1usb_1_1ut_1_1AccessoryModeQueryChainUnitTest.md#variable-queryfactorymock-)**  |
| USBWrapperMock::DummyDeviceHandle | **[dummyDeviceHandle_](/Classes/d3/da1/classaasdk_1_1usb_1_1ut_1_1AccessoryModeQueryChainUnitTest.md#variable-dummydevicehandle-)**  |
| [DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle) | **[deviceHandle_](/Classes/d3/da1/classaasdk_1_1usb_1_1ut_1_1AccessoryModeQueryChainUnitTest.md#variable-devicehandle-)**  |
| std::shared_ptr< AccessoryModeQueryMock > | **[queryMock_](/Classes/d3/da1/classaasdk_1_1usb_1_1ut_1_1AccessoryModeQueryChainUnitTest.md#variable-querymock-)**  |
| AccessoryModeQueryChainPromiseHandlerMock | **[promiseHandlerMock_](/Classes/d3/da1/classaasdk_1_1usb_1_1ut_1_1AccessoryModeQueryChainUnitTest.md#variable-promisehandlermock-)**  |
| [IAccessoryModeQueryChain::Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[promise_](/Classes/d3/da1/classaasdk_1_1usb_1_1ut_1_1AccessoryModeQueryChainUnitTest.md#variable-promise-)**  |

## Protected Functions Documentation

### function AccessoryModeQueryChainUnitTest

```cpp
inline AccessoryModeQueryChainUnitTest()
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


### variable queryFactoryMock_

```cpp
AccessoryModeQueryFactoryMock queryFactoryMock_;
```


### variable dummyDeviceHandle_

```cpp
USBWrapperMock::DummyDeviceHandle dummyDeviceHandle_;
```


### variable deviceHandle_

```cpp
DeviceHandle deviceHandle_;
```


### variable queryMock_

```cpp
std::shared_ptr< AccessoryModeQueryMock > queryMock_;
```


### variable promiseHandlerMock_

```cpp
AccessoryModeQueryChainPromiseHandlerMock promiseHandlerMock_;
```


### variable promise_

```cpp
IAccessoryModeQueryChain::Promise::Pointer promise_;
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000