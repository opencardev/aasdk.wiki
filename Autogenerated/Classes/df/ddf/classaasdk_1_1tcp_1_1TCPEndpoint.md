---
title: aasdk::tcp::TCPEndpoint

---

# aasdk::tcp::TCPEndpoint






`#include <TCPEndpoint.hpp>`

Inherits from [aasdk::tcp::ITCPEndpoint](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md), std::enable_shared_from_this< TCPEndpoint >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TCPEndpoint](/Classes/df/ddf/classaasdk_1_1tcp_1_1TCPEndpoint.md#function-tcpendpoint)**([ITCPWrapper](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md) & tcpWrapper, [SocketPointer](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-socketpointer) socket) |
| virtual [void](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-promise) | **[send](/Classes/df/ddf/classaasdk_1_1tcp_1_1TCPEndpoint.md#function-send)**([common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) buffer, [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| virtual [void](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-promise) | **[receive](/Classes/df/ddf/classaasdk_1_1tcp_1_1TCPEndpoint.md#function-receive)**([common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) buffer, [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| virtual [void](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-promise) | **[stop](/Classes/df/ddf/classaasdk_1_1tcp_1_1TCPEndpoint.md#function-stop)**() override |

## Additional inherited members

**Public Types inherited from [aasdk::tcp::ITCPEndpoint](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md)**

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [ITCPEndpoint](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md) > | **[Pointer](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [size_t](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-promise) > | **[Promise](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-promise)**  |
| using std::shared_ptr< [boost::asio::ip::tcp::socket](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise) > | **[SocketPointer](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-socketpointer)**  |

**Public Functions inherited from [aasdk::tcp::ITCPEndpoint](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md)**

|                | Name           |
| -------------- | -------------- |
| virtual | **[~ITCPEndpoint](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#function-~itcpendpoint)**() =default |


## Public Functions Documentation

### function TCPEndpoint

```cpp
TCPEndpoint(
    ITCPWrapper & tcpWrapper,
    SocketPointer socket
)
```


### function send

```cpp
virtual void send(
    common::DataConstBuffer buffer,
    Promise::Pointer promise
) override
```


**Reimplements**: [aasdk::tcp::ITCPEndpoint::send](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#function-send)


### function receive

```cpp
virtual void receive(
    common::DataBuffer buffer,
    Promise::Pointer promise
) override
```


**Reimplements**: [aasdk::tcp::ITCPEndpoint::receive](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#function-receive)


### function stop

```cpp
virtual void stop() override
```


**Reimplements**: [aasdk::tcp::ITCPEndpoint::stop](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#function-stop)


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000