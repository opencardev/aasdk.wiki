---
title: aasdk::tcp::ITCPEndpoint

---

# aasdk::tcp::ITCPEndpoint






`#include <ITCPEndpoint.hpp>`

Inherited by [aasdk::tcp::TCPEndpoint](/Classes/df/ddf/classaasdk_1_1tcp_1_1TCPEndpoint.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [ITCPEndpoint](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md) > | **[Pointer](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [size_t](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-promise) > | **[Promise](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-promise)**  |
| using std::shared_ptr< [boost::asio::ip::tcp::socket](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise) > | **[SocketPointer](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-socketpointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual | **[~ITCPEndpoint](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#function-~itcpendpoint)**() =default |
| virtual [void](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-promise) | **[send](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#function-send)**([common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) buffer, [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual [void](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-promise) | **[receive](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#function-receive)**([common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) buffer, [Promise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual [void](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-promise) | **[stop](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#function-stop)**() =0 |

## Public Types Documentation

### using Pointer

```cpp
using aasdk::tcp::ITCPEndpoint::Pointer =  std::shared_ptr<ITCPEndpoint>;
```


### using Promise

```cpp
using aasdk::tcp::ITCPEndpoint::Promise =  io::Promise<size_t>;
```


### using SocketPointer

```cpp
using aasdk::tcp::ITCPEndpoint::SocketPointer =  std::shared_ptr<boost::asio::ip::tcp::socket>;
```


## Public Functions Documentation

### function ~ITCPEndpoint

```cpp
virtual ~ITCPEndpoint() =default
```


### function send

```cpp
virtual void send(
    common::DataConstBuffer buffer,
    Promise::Pointer promise
) =0
```


**Reimplemented by**: [aasdk::tcp::TCPEndpoint::send](/Classes/df/ddf/classaasdk_1_1tcp_1_1TCPEndpoint.md#function-send)


### function receive

```cpp
virtual void receive(
    common::DataBuffer buffer,
    Promise::Pointer promise
) =0
```


**Reimplemented by**: [aasdk::tcp::TCPEndpoint::receive](/Classes/df/ddf/classaasdk_1_1tcp_1_1TCPEndpoint.md#function-receive)


### function stop

```cpp
virtual void stop() =0
```


**Reimplemented by**: [aasdk::tcp::TCPEndpoint::stop](/Classes/df/ddf/classaasdk_1_1tcp_1_1TCPEndpoint.md#function-stop)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000