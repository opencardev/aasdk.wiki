---
title: aasdk::usb::ut::AccessoryModeSendStringQueryUnitTest

---

# aasdk::usb::ut::AccessoryModeSendStringQueryUnitTest





Inherits from testing::Test

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[AccessoryModeSendStringQueryUnitTest](/Classes/dc/d44/classaasdk_1_1usb_1_1ut_1_1AccessoryModeSendStringQueryUnitTest.md#function-accessorymodesendstringqueryunittest)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service | **[ioService_](/Classes/dc/d44/classaasdk_1_1usb_1_1ut_1_1AccessoryModeSendStringQueryUnitTest.md#variable-ioservice-)**  |
| USBWrapperMock | **[usbWrapperMock_](/Classes/dc/d44/classaasdk_1_1usb_1_1ut_1_1AccessoryModeSendStringQueryUnitTest.md#variable-usbwrappermock-)**  |
| std::shared_ptr< USBEndpointMock > | **[usbEndpointMock_](/Classes/dc/d44/classaasdk_1_1usb_1_1ut_1_1AccessoryModeSendStringQueryUnitTest.md#variable-usbendpointmock-)**  |
| [IUSBEndpoint::Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer) | **[usbEndpoint_](/Classes/dc/d44/classaasdk_1_1usb_1_1ut_1_1AccessoryModeSendStringQueryUnitTest.md#variable-usbendpoint-)**  |
| AccessoryModeQueryPromiseHandlerMock | **[promiseHandlerMock_](/Classes/dc/d44/classaasdk_1_1usb_1_1ut_1_1AccessoryModeSendStringQueryUnitTest.md#variable-promisehandlermock-)**  |
| [IAccessoryModeQuery::Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[promise_](/Classes/dc/d44/classaasdk_1_1usb_1_1ut_1_1AccessoryModeSendStringQueryUnitTest.md#variable-promise-)**  |
| constexpr uint32_t | **[USB_TYPE_VENDOR](/Classes/dc/d44/classaasdk_1_1usb_1_1ut_1_1AccessoryModeSendStringQueryUnitTest.md#variable-usb-type-vendor)**  |
| constexpr uint32_t | **[ACC_REQ_SEND_STRING](/Classes/dc/d44/classaasdk_1_1usb_1_1ut_1_1AccessoryModeSendStringQueryUnitTest.md#variable-acc-req-send-string)**  |

## Protected Functions Documentation

### function AccessoryModeSendStringQueryUnitTest

```cpp
inline AccessoryModeSendStringQueryUnitTest()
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


### variable usbEndpointMock_

```cpp
std::shared_ptr< USBEndpointMock > usbEndpointMock_;
```


### variable usbEndpoint_

```cpp
IUSBEndpoint::Pointer usbEndpoint_;
```


### variable promiseHandlerMock_

```cpp
AccessoryModeQueryPromiseHandlerMock promiseHandlerMock_;
```


### variable promise_

```cpp
IAccessoryModeQuery::Promise::Pointer promise_;
```


### variable USB_TYPE_VENDOR

```cpp
static constexpr uint32_t USB_TYPE_VENDOR = 0x40;
```


### variable ACC_REQ_SEND_STRING

```cpp
static constexpr uint32_t ACC_REQ_SEND_STRING = 52;
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000