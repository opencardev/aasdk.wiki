---
title: aasdk::usb::ut::AccessoryModeProtocolVersionQueryUnitTest

---

# aasdk::usb::ut::AccessoryModeProtocolVersionQueryUnitTest





Inherits from testing::Test

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[AccessoryModeProtocolVersionQueryUnitTest](/Classes/d9/d45/classaasdk_1_1usb_1_1ut_1_1AccessoryModeProtocolVersionQueryUnitTest.md#function-accessorymodeprotocolversionqueryunittest)**() |
| void | **[scenario_ValidProtocolVersion](/Classes/d9/d45/classaasdk_1_1usb_1_1ut_1_1AccessoryModeProtocolVersionQueryUnitTest.md#function-scenario-validprotocolversion)**(uint16_t protocolVersion) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service | **[ioService_](/Classes/d9/d45/classaasdk_1_1usb_1_1ut_1_1AccessoryModeProtocolVersionQueryUnitTest.md#variable-ioservice-)**  |
| USBWrapperMock | **[usbWrapperMock_](/Classes/d9/d45/classaasdk_1_1usb_1_1ut_1_1AccessoryModeProtocolVersionQueryUnitTest.md#variable-usbwrappermock-)**  |
| std::shared_ptr< USBEndpointMock > | **[usbEndpointMock_](/Classes/d9/d45/classaasdk_1_1usb_1_1ut_1_1AccessoryModeProtocolVersionQueryUnitTest.md#variable-usbendpointmock-)**  |
| [IUSBEndpoint::Pointer](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md#using-pointer) | **[usbEndpoint_](/Classes/d9/d45/classaasdk_1_1usb_1_1ut_1_1AccessoryModeProtocolVersionQueryUnitTest.md#variable-usbendpoint-)**  |
| AccessoryModeQueryPromiseHandlerMock | **[promiseHandlerMock_](/Classes/d9/d45/classaasdk_1_1usb_1_1ut_1_1AccessoryModeProtocolVersionQueryUnitTest.md#variable-promisehandlermock-)**  |
| [IAccessoryModeQuery::Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[promise_](/Classes/d9/d45/classaasdk_1_1usb_1_1ut_1_1AccessoryModeProtocolVersionQueryUnitTest.md#variable-promise-)**  |
| constexpr uint32_t | **[USB_TYPE_VENDOR](/Classes/d9/d45/classaasdk_1_1usb_1_1ut_1_1AccessoryModeProtocolVersionQueryUnitTest.md#variable-usb-type-vendor)**  |
| constexpr uint32_t | **[ACC_REQ_GET_PROTOCOL](/Classes/d9/d45/classaasdk_1_1usb_1_1ut_1_1AccessoryModeProtocolVersionQueryUnitTest.md#variable-acc-req-get-protocol)**  |

## Protected Functions Documentation

### function AccessoryModeProtocolVersionQueryUnitTest

```cpp
inline AccessoryModeProtocolVersionQueryUnitTest()
```


### function scenario_ValidProtocolVersion

```cpp
inline void scenario_ValidProtocolVersion(
    uint16_t protocolVersion
)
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


### variable ACC_REQ_GET_PROTOCOL

```cpp
static constexpr uint32_t ACC_REQ_GET_PROTOCOL = 51;
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000