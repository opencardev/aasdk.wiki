---
title: aasdk::transport::TCPTransport
summary: Concrete ITransport implementation for network-based communication via TCP. 

---

# aasdk::transport::TCPTransport



Concrete [ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md) implementation for network-based communication via TCP.  [More...](#detailed-description)


`#include <TCPTransport.hpp>`

Inherits from [aasdk::transport::Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md), [aasdk::transport::ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md), std::enable_shared_from_this< Transport >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TCPTransport](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md#function-tcptransport)**(boost::asio::io_service & ioService, [tcp::ITCPEndpoint::Pointer](/Classes/da/d89/classaasdk_1_1tcp_1_1ITCPEndpoint.md#using-pointer) tcpEndpoint)<br>Construct a [TCPTransport](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md) with a connected TCP socket.  |
| virtual void | **[stop](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md#function-stop)**() override<br>Stop TCP transport and close socket.  |

## Additional inherited members

**Protected Types inherited from [aasdk::transport::Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md)**

|                | Name           |
| -------------- | -------------- |
| using std::list< std::pair< size_t, [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) > > | **[ReceiveQueue](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#using-receivequeue)**  |
| using std::list< std::pair< [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data), [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) > > | **[SendQueue](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#using-sendqueue)**  |

**Public Functions inherited from [aasdk::transport::Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md)**

|                | Name           |
| -------------- | -------------- |
| | **[Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-transport)**(boost::asio::io_service & ioService) |
| | **[Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-transport)**(const [Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md) & ) =delete |
| [Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md) & | **[operator=](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-operator=)**(const [Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md) & ) =delete |
| virtual void | **[receive](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-receive)**(size_t size, [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override<br>Queue a receive request for N bytes from the transport.  |
| void | **[send](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-send)**([common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) data, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

**Protected Functions inherited from [aasdk::transport::Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md)**

|                | Name           |
| -------------- | -------------- |
| void | **[receiveHandler](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-receivehandler)**(size_t bytesTransferred) |
| void | **[distributeReceivedData](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-distributereceiveddata)**() |
| void | **[rejectReceivePromises](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-rejectreceivepromises)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) |

**Protected Attributes inherited from [aasdk::transport::Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md)**

|                | Name           |
| -------------- | -------------- |
| [DataSink](/Classes/de/d84/classaasdk_1_1transport_1_1DataSink.md) | **[receivedDataSink_](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#variable-receiveddatasink-)**  |
| boost::asio::io_service::strand | **[receiveStrand_](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#variable-receivestrand-)**  |
| [ReceiveQueue](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#using-receivequeue) | **[receiveQueue_](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#variable-receivequeue-)**  |
| boost::asio::io_service::strand | **[sendStrand_](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#variable-sendstrand-)**  |
| [SendQueue](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#using-sendqueue) | **[sendQueue_](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#variable-sendqueue-)**  |

**Public Types inherited from [aasdk::transport::ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md)**

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md) > | **[Pointer](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) > | **[ReceivePromise](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#using-receivepromise)** <br>Promise type for receive operations: resolves with received data.  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< void > | **[SendPromise](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#using-sendpromise)** <br>Promise type for send operations: resolves with void (success/failure only)  |

**Public Functions inherited from [aasdk::transport::ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md)**

|                | Name           |
| -------------- | -------------- |
| | **[ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-itransport)**() =default |
| virtual | **[~ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-~itransport)**() =default |
| virtual void | **[receive](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-receive)**(size_t size, [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0<br>Asynchronously receive up to size bytes from the transport.  |
| virtual void | **[send](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-send)**([common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) data, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0<br>Asynchronously send data to the transport.  |


## Detailed Description

```cpp
class aasdk::transport::TCPTransport;
```

Concrete [ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md) implementation for network-based communication via TCP. 

[TCPTransport](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md) provides Android Auto protocol communication over TCP sockets, enabling wireless deployment and remote testing. Useful for:

* Wireless head units (Wi-Fi connected to phone)
* Simulator/emulator testing (localhost connections)
* Remote diagnostics and development

Network Topology:

* Phone connects to accessory over Wi-Fi or cellular IP network
* TCP server listens on accessory (port configurable, typically 5037)
* Phone initiates connection; establishes secure tunnel
* Android Auto protocol frames flow over TCP (same as USB)

Typical TCP connection flow (~500ms-2s latency due to network): T+0ms [Phone joins Wi-Fi network, obtains accessory IP] T+100ms Phone initiates TCP connect to accessory:5037 T+200ms Accessory accepts TCP connection; socket established T+300ms [TCPTransport](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md) created with socket handle T+400ms receive(1024, promise) queued; TCP socket monitored T+600ms [Phone sends auth message over TCP] T+800ms [TCPTransport.receiveHandler()](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-receivehandler) invoked with message T+900ms promise->resolve(authData) T+1000ms send(response, sendPromise) queued to TCP socket T+1200ms TCP driver transmits data T+1400ms sendHandler() confirms; sendPromise->resolve()

Reliability: TCP provides retransmission and ordering guarantees; packet loss is handled transparently by the kernel. Timeout on receive/send indicates network disconnection or severe congestion.

Wireless Considerations:

* Latency: 50-200ms typical (vs USB ~10-60ms)
* Bandwidth: Adequate for Android Auto (audio/video/nav streams)
* Stability: Depends on Wi-Fi signal strength and congestion
* Handoff: May disconnect if phone moves between networks

Error Handling:

* If TCP connection drops (phone leaves Wi-Fi, router resets), [stop()](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md#function-stop) is called
* All pending promises are rejected with TRANSPORT_ERROR
* Application must restart discovery via network connection layer

Thread Safety: Inherits from [Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md) base class. All operations are async and serialised; safe to call from any thread. 

## Public Functions Documentation

### function TCPTransport

```cpp
TCPTransport(
    boost::asio::io_service & ioService,
    tcp::ITCPEndpoint::Pointer tcpEndpoint
)
```

Construct a [TCPTransport](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md) with a connected TCP socket. 

**Parameters**: 

  * **ioService** Boost ASIO io_service for async socket operations 
  * **tcpEndpoint** Connected TCP socket endpoint (phone or test client)



Note: ioService and tcpEndpoint must remain valid until [TCPTransport](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md) is destroyed. 


### function stop

```cpp
virtual void stop() override
```

Stop TCP transport and close socket. 

**Reimplements**: [aasdk::transport::ITransport::stop](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-stop)


Closes the TCP socket and cancels any in-flight send/receive operations. All pending promises are rejected with TRANSPORT_STOPPED. 


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000