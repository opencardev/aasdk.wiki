---
title: aasdk::tcp::TCPWrapper

---

# aasdk::tcp::TCPWrapper






`#include <TCPWrapper.hpp>`

Inherits from [aasdk::tcp::ITCPWrapper](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual void | **[asyncWrite](/Classes/d1/d95/classaasdk_1_1tcp_1_1TCPWrapper.md#function-asyncwrite)**(boost::asio::ip::tcp::socket & socket, [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) buffer, [Handler](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#using-handler) handler) override |
| virtual void | **[asyncRead](/Classes/d1/d95/classaasdk_1_1tcp_1_1TCPWrapper.md#function-asyncread)**(boost::asio::ip::tcp::socket & socket, [common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) buffer, [Handler](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#using-handler) handler) override |
| virtual void | **[close](/Classes/d1/d95/classaasdk_1_1tcp_1_1TCPWrapper.md#function-close)**(boost::asio::ip::tcp::socket & socket) override |
| virtual void | **[asyncConnect](/Classes/d1/d95/classaasdk_1_1tcp_1_1TCPWrapper.md#function-asyncconnect)**(boost::asio::ip::tcp::socket & socket, const std::string & hostname, uint16_t port, [ConnectHandler](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#using-connecthandler) handler) override |
| virtual boost::system::error_code | **[connect](/Classes/d1/d95/classaasdk_1_1tcp_1_1TCPWrapper.md#function-connect)**(boost::asio::ip::tcp::socket & socket, const std::string & hostname, uint16_t port) override |

## Additional inherited members

**Public Types inherited from [aasdk::tcp::ITCPWrapper](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md)**

|                | Name           |
| -------------- | -------------- |
| using std::function< void(const boost::system::error_code &, size_t)> | **[Handler](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#using-handler)**  |
| using std::function< void(const boost::system::error_code &)> | **[ConnectHandler](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#using-connecthandler)**  |

**Public Functions inherited from [aasdk::tcp::ITCPWrapper](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md)**

|                | Name           |
| -------------- | -------------- |
| virtual | **[~ITCPWrapper](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#function-~itcpwrapper)**() =default |


## Public Functions Documentation

### function asyncWrite

```cpp
virtual void asyncWrite(
    boost::asio::ip::tcp::socket & socket,
    common::DataConstBuffer buffer,
    Handler handler
) override
```


**Reimplements**: [aasdk::tcp::ITCPWrapper::asyncWrite](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#function-asyncwrite)


### function asyncRead

```cpp
virtual void asyncRead(
    boost::asio::ip::tcp::socket & socket,
    common::DataBuffer buffer,
    Handler handler
) override
```


**Reimplements**: [aasdk::tcp::ITCPWrapper::asyncRead](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#function-asyncread)


### function close

```cpp
virtual void close(
    boost::asio::ip::tcp::socket & socket
) override
```


**Reimplements**: [aasdk::tcp::ITCPWrapper::close](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#function-close)


### function asyncConnect

```cpp
virtual void asyncConnect(
    boost::asio::ip::tcp::socket & socket,
    const std::string & hostname,
    uint16_t port,
    ConnectHandler handler
) override
```


**Reimplements**: [aasdk::tcp::ITCPWrapper::asyncConnect](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#function-asyncconnect)


### function connect

```cpp
virtual boost::system::error_code connect(
    boost::asio::ip::tcp::socket & socket,
    const std::string & hostname,
    uint16_t port
) override
```


**Reimplements**: [aasdk::tcp::ITCPWrapper::connect](/Classes/df/d74/classaasdk_1_1tcp_1_1ITCPWrapper.md#function-connect)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000