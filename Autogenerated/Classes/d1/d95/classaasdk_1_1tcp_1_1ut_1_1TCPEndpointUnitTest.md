---
title: aasdk::tcp::ut::TCPEndpointUnitTest

---

# aasdk::tcp::ut::TCPEndpointUnitTest





Inherits from testing::Test

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[TCPEndpointUnitTest](/Classes/d1/d95/classaasdk_1_1tcp_1_1ut_1_1TCPEndpointUnitTest.md#function-tcpendpointunittest)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| TCPWrapperMock | **[tcpWrapperMock_](/Classes/d1/d95/classaasdk_1_1tcp_1_1ut_1_1TCPEndpointUnitTest.md#variable-tcpwrappermock-)**  |
| TCPEndpointPromiseHandlerMock | **[promiseHandlerMock_](/Classes/d1/d95/classaasdk_1_1tcp_1_1ut_1_1TCPEndpointUnitTest.md#variable-promisehandlermock-)**  |
| boost::asio::io_service | **[ioService_](/Classes/d1/d95/classaasdk_1_1tcp_1_1ut_1_1TCPEndpointUnitTest.md#variable-ioservice-)**  |
| [ITCPEndpoint::SocketPointer](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-socketpointer) | **[socket_](/Classes/d1/d95/classaasdk_1_1tcp_1_1ut_1_1TCPEndpointUnitTest.md#variable-socket-)**  |
| [ITCPEndpoint::Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[promise_](/Classes/d1/d95/classaasdk_1_1tcp_1_1ut_1_1TCPEndpointUnitTest.md#variable-promise-)**  |

## Protected Functions Documentation

### function TCPEndpointUnitTest

```cpp
inline TCPEndpointUnitTest()
```


## Protected Attributes Documentation

### variable tcpWrapperMock_

```cpp
TCPWrapperMock tcpWrapperMock_;
```


### variable promiseHandlerMock_

```cpp
TCPEndpointPromiseHandlerMock promiseHandlerMock_;
```


### variable ioService_

```cpp
boost::asio::io_service ioService_;
```


### variable socket_

```cpp
ITCPEndpoint::SocketPointer socket_;
```


### variable promise_

```cpp
ITCPEndpoint::Promise::Pointer promise_;
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000