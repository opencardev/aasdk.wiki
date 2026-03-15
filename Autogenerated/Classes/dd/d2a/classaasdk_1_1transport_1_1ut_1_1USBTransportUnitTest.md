---
title: aasdk::transport::ut::USBTransportUnitTest

---

# aasdk::transport::ut::USBTransportUnitTest





Inherits from testing::Test

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[USBTransportUnitTest](/Classes/dd/d2a/classaasdk_1_1transport_1_1ut_1_1USBTransportUnitTest.md#function-usbtransportunittest)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service | **[ioService_](/Classes/dd/d2a/classaasdk_1_1transport_1_1ut_1_1USBTransportUnitTest.md#variable-ioservice-)**  |
| usb::ut::USBEndpointMock | **[inEndpointMock_](/Classes/dd/d2a/classaasdk_1_1transport_1_1ut_1_1USBTransportUnitTest.md#variable-inendpointmock-)**  |
| usb::ut::USBEndpointMock | **[outEndpointMock_](/Classes/dd/d2a/classaasdk_1_1transport_1_1ut_1_1USBTransportUnitTest.md#variable-outendpointmock-)**  |
| TransportReceivePromiseHandlerMock | **[receivePromiseHandlerMock_](/Classes/dd/d2a/classaasdk_1_1transport_1_1ut_1_1USBTransportUnitTest.md#variable-receivepromisehandlermock-)**  |
| [ITransport::ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[receivePromise_](/Classes/dd/d2a/classaasdk_1_1transport_1_1ut_1_1USBTransportUnitTest.md#variable-receivepromise-)**  |
| TransportSendPromiseHandlerMock | **[sendPromiseHandlerMock_](/Classes/dd/d2a/classaasdk_1_1transport_1_1ut_1_1USBTransportUnitTest.md#variable-sendpromisehandlermock-)**  |
| [ITransport::SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[sendPromise_](/Classes/dd/d2a/classaasdk_1_1transport_1_1ut_1_1USBTransportUnitTest.md#variable-sendpromise-)**  |
| usb::ut::AOAPDeviceMock | **[aoapDeviceMock_](/Classes/dd/d2a/classaasdk_1_1transport_1_1ut_1_1USBTransportUnitTest.md#variable-aoapdevicemock-)**  |
| [usb::IAOAPDevice::Pointer](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#using-pointer) | **[aoapDevice_](/Classes/dd/d2a/classaasdk_1_1transport_1_1ut_1_1USBTransportUnitTest.md#variable-aoapdevice-)**  |

## Protected Functions Documentation

### function USBTransportUnitTest

```cpp
inline USBTransportUnitTest()
```


## Protected Attributes Documentation

### variable ioService_

```cpp
boost::asio::io_service ioService_;
```


### variable inEndpointMock_

```cpp
usb::ut::USBEndpointMock inEndpointMock_;
```


### variable outEndpointMock_

```cpp
usb::ut::USBEndpointMock outEndpointMock_;
```


### variable receivePromiseHandlerMock_

```cpp
TransportReceivePromiseHandlerMock receivePromiseHandlerMock_;
```


### variable receivePromise_

```cpp
ITransport::ReceivePromise::Pointer receivePromise_;
```


### variable sendPromiseHandlerMock_

```cpp
TransportSendPromiseHandlerMock sendPromiseHandlerMock_;
```


### variable sendPromise_

```cpp
ITransport::SendPromise::Pointer sendPromise_;
```


### variable aoapDeviceMock_

```cpp
usb::ut::AOAPDeviceMock aoapDeviceMock_;
```


### variable aoapDevice_

```cpp
usb::IAOAPDevice::Pointer aoapDevice_;
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000