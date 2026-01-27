---
title: aasdk::tcp::ITCPWrapper

---

# aasdk::tcp::ITCPWrapper






`#include <ITCPWrapper.hpp>`

Inherited by [aasdk::tcp::TCPWrapper](/Classes/d1/d95/classaasdk_1_1tcp_1_1TCPWrapper.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::function< void(const boost::system::error_code &, size_t)> | **[Handler](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#using-handler)**  |
| using std::function< void(const boost::system::error_code &)> | **[ConnectHandler](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#using-connecthandler)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual | **[~ITCPWrapper](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#function-~itcpwrapper)**() =default |
| virtual void | **[asyncWrite](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#function-asyncwrite)**(boost::asio::ip::tcp::socket & socket, [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) buffer, [Handler](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#using-handler) handler) =0 |
| virtual void | **[asyncRead](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#function-asyncread)**(boost::asio::ip::tcp::socket & socket, [common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) buffer, [Handler](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#using-handler) handler) =0 |
| virtual void | **[close](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#function-close)**(boost::asio::ip::tcp::socket & socket) =0 |
| virtual void | **[asyncConnect](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#function-asyncconnect)**(boost::asio::ip::tcp::socket & socket, const std::string & hostname, uint16_t port, [ConnectHandler](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#using-connecthandler) handler) =0 |
| virtual boost::system::error_code | **[connect](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#function-connect)**(boost::asio::ip::tcp::socket & socket, const std::string & hostname, uint16_t port) =0 |

## Public Types Documentation

### using Handler

```cpp
using aasdk::tcp::ITCPWrapper::Handler =  std::function<void(const boost::system::error_code &, size_t)>;
```


### using ConnectHandler

```cpp
using aasdk::tcp::ITCPWrapper::ConnectHandler =  std::function<void(const boost::system::error_code &)>;
```


## Public Functions Documentation

### function ~ITCPWrapper

```cpp
virtual ~ITCPWrapper() =default
```


### function asyncWrite

```cpp
virtual void asyncWrite(
    boost::asio::ip::tcp::socket & socket,
    common::DataConstBuffer buffer,
    Handler handler
) =0
```


**Reimplemented by**: [aasdk::tcp::TCPWrapper::asyncWrite](/Classes/d1/d95/classaasdk_1_1tcp_1_1TCPWrapper.md#function-asyncwrite)


### function asyncRead

```cpp
virtual void asyncRead(
    boost::asio::ip::tcp::socket & socket,
    common::DataBuffer buffer,
    Handler handler
) =0
```


**Reimplemented by**: [aasdk::tcp::TCPWrapper::asyncRead](/Classes/d1/d95/classaasdk_1_1tcp_1_1TCPWrapper.md#function-asyncread)


### function close

```cpp
virtual void close(
    boost::asio::ip::tcp::socket & socket
) =0
```


**Reimplemented by**: [aasdk::tcp::TCPWrapper::close](/Classes/d1/d95/classaasdk_1_1tcp_1_1TCPWrapper.md#function-close)


### function asyncConnect

```cpp
virtual void asyncConnect(
    boost::asio::ip::tcp::socket & socket,
    const std::string & hostname,
    uint16_t port,
    ConnectHandler handler
) =0
```


**Reimplemented by**: [aasdk::tcp::TCPWrapper::asyncConnect](/Classes/d1/d95/classaasdk_1_1tcp_1_1TCPWrapper.md#function-asyncconnect)


### function connect

```cpp
virtual boost::system::error_code connect(
    boost::asio::ip::tcp::socket & socket,
    const std::string & hostname,
    uint16_t port
) =0
```


**Reimplemented by**: [aasdk::tcp::TCPWrapper::connect](/Classes/d1/d95/classaasdk_1_1tcp_1_1TCPWrapper.md#function-connect)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000