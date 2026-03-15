---
title: aasdk::transport::ut::TCPTransportUnitTest

---

# aasdk::transport::ut::TCPTransportUnitTest





Inherits from testing::Test

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[TCPTransportUnitTest](/Classes/d3/d28/classaasdk_1_1transport_1_1ut_1_1TCPTransportUnitTest.md#function-tcptransportunittest)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service | **[ioService_](/Classes/d3/d28/classaasdk_1_1transport_1_1ut_1_1TCPTransportUnitTest.md#variable-ioservice-)**  |
| tcp::ut::TCPEndpointMock | **[tcpEndpointMock_](/Classes/d3/d28/classaasdk_1_1transport_1_1ut_1_1TCPTransportUnitTest.md#variable-tcpendpointmock-)**  |
| TransportReceivePromiseHandlerMock | **[receivePromiseHandlerMock_](/Classes/d3/d28/classaasdk_1_1transport_1_1ut_1_1TCPTransportUnitTest.md#variable-receivepromisehandlermock-)**  |
| [ITransport::ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[receivePromise_](/Classes/d3/d28/classaasdk_1_1transport_1_1ut_1_1TCPTransportUnitTest.md#variable-receivepromise-)**  |
| TransportSendPromiseHandlerMock | **[sendPromiseHandlerMock_](/Classes/d3/d28/classaasdk_1_1transport_1_1ut_1_1TCPTransportUnitTest.md#variable-sendpromisehandlermock-)**  |
| [ITransport::SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[sendPromise_](/Classes/d3/d28/classaasdk_1_1transport_1_1ut_1_1TCPTransportUnitTest.md#variable-sendpromise-)**  |
| [tcp::ITCPEndpoint::Pointer](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-pointer) | **[tcpEndpoint_](/Classes/d3/d28/classaasdk_1_1transport_1_1ut_1_1TCPTransportUnitTest.md#variable-tcpendpoint-)**  |

## Protected Functions Documentation

### function TCPTransportUnitTest

```cpp
inline TCPTransportUnitTest()
```


## Protected Attributes Documentation

### variable ioService_

```cpp
boost::asio::io_service ioService_;
```


### variable tcpEndpointMock_

```cpp
tcp::ut::TCPEndpointMock tcpEndpointMock_;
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


### variable tcpEndpoint_

```cpp
tcp::ITCPEndpoint::Pointer tcpEndpoint_;
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000