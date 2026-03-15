---
title: aasdk::transport::Transport

---

# aasdk::transport::Transport






`#include <Transport.hpp>`

Inherits from [aasdk::transport::ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md), std::enable_shared_from_this< Transport >

Inherited by [aasdk::transport::TCPTransport](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md), [aasdk::transport::USBTransport](/Classes/db/df3/classaasdk_1_1transport_1_1USBTransport.md)

## Protected Types

|                | Name           |
| -------------- | -------------- |
| using std::list< std::pair< size_t, [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) > > | **[ReceiveQueue](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#using-receivequeue)**  |
| using std::list< std::pair< [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data), [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) > > | **[SendQueue](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#using-sendqueue)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-transport)**(boost::asio::io_service & ioService) |
| | **[Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-transport)**(const [Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md) & ) =delete |
| [Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md) & | **[operator=](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-operator=)**(const [Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md) & ) =delete |
| virtual void | **[receive](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-receive)**(size_t size, [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override<br>Queue a receive request for N bytes from the transport.  |
| void | **[send](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-send)**([common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) data, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[receiveHandler](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-receivehandler)**(size_t bytesTransferred) |
| void | **[distributeReceivedData](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-distributereceiveddata)**() |
| void | **[rejectReceivePromises](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-rejectreceivepromises)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) |
| virtual void | **[enqueueReceive](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-enqueuereceive)**([common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) buffer) =0 |
| virtual void | **[enqueueSend](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-enqueuesend)**(SendQueue::iterator queueElement) =0 |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [DataSink](/Classes/de/d84/classaasdk_1_1transport_1_1DataSink.md) | **[receivedDataSink_](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#variable-receiveddatasink-)**  |
| boost::asio::io_service::strand | **[receiveStrand_](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#variable-receivestrand-)**  |
| [ReceiveQueue](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#using-receivequeue) | **[receiveQueue_](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#variable-receivequeue-)**  |
| boost::asio::io_service::strand | **[sendStrand_](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#variable-sendstrand-)**  |
| [SendQueue](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#using-sendqueue) | **[sendQueue_](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#variable-sendqueue-)**  |

## Additional inherited members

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
| virtual void | **[stop](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-stop)**() =0<br>Stop the transport and reject all pending operations.  |


## Protected Types Documentation

### using ReceiveQueue

```cpp
using aasdk::transport::Transport::ReceiveQueue =  std::list<std::pair<size_t, ReceivePromise::Pointer> >;
```


### using SendQueue

```cpp
using aasdk::transport::Transport::SendQueue =  std::list<std::pair<common::Data, SendPromise::Pointer> >;
```


## Public Functions Documentation

### function Transport

```cpp
Transport(
    boost::asio::io_service & ioService
)
```


### function Transport

```cpp
Transport(
    const Transport & 
) =delete
```


### function operator=

```cpp
Transport & operator=(
    const Transport & 
) =delete
```


### function receive

```cpp
virtual void receive(
    size_t size,
    ReceivePromise::Pointer promise
) override
```

Queue a receive request for N bytes from the transport. 

**Parameters**: 

  * **size** Number of bytes to wait for before resolving promise 
  * **promise** Promise that resolves when N bytes available, or rejects on error 


**Reimplements**: [aasdk::transport::ITransport::receive](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-receive)


This method asynchronously waits for the specified number of bytes to become available in the receive buffer. When sufficient data is available, the promise is resolved with that data. This enables size-based flow control where the caller reads fixed-size headers first, then payload frames.

Scenario: Receiving a frame from USB transport:

* T+0ms: Messenger calls receive(4) for header size
* T+0ms: Buffer empty; enqueueReceive(1500) dispatches to USB layer
* T+0ms: USB bulk transfer scheduled to endpoint
* T+15ms: 1500 bytes arrive; receiveHandler(1500) called
* T+15ms: [distributeReceivedData()](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-distributereceiveddata) checks: 4 bytes available for header
* T+15ms: Promise resolved with 4-byte header
* Messenger parses header, determines 512-byte payload follows
* Messenger calls receive(512) for payload
* T+15ms: [distributeReceivedData()](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-distributereceiveddata) finds 1496 bytes in buffer
* T+15ms: 512 bytes consumed, remaining 984 stay buffered
* Next frame can be partially available before payload request arrives

Thread Safety: All buffer operations dispatched to receiveStrand_.


### function send

```cpp
void send(
    common::Data data,
    SendPromise::Pointer promise
) override
```


## Protected Functions Documentation

### function receiveHandler

```cpp
void receiveHandler(
    size_t bytesTransferred
)
```


### function distributeReceivedData

```cpp
void distributeReceivedData()
```


### function rejectReceivePromises

```cpp
void rejectReceivePromises(
    const error::Error & e
)
```


### function enqueueReceive

```cpp
virtual void enqueueReceive(
    common::DataBuffer buffer
) =0
```


**Reimplemented by**: [aasdk::transport::TCPTransport::enqueueReceive](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md#function-enqueuereceive), [aasdk::transport::USBTransport::enqueueReceive](/Classes/db/df3/classaasdk_1_1transport_1_1USBTransport.md#function-enqueuereceive)


### function enqueueSend

```cpp
virtual void enqueueSend(
    SendQueue::iterator queueElement
) =0
```


**Reimplemented by**: [aasdk::transport::TCPTransport::enqueueSend](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md#function-enqueuesend), [aasdk::transport::USBTransport::enqueueSend](/Classes/db/df3/classaasdk_1_1transport_1_1USBTransport.md#function-enqueuesend)


## Protected Attributes Documentation

### variable receivedDataSink_

```cpp
DataSink receivedDataSink_;
```


### variable receiveStrand_

```cpp
boost::asio::io_service::strand receiveStrand_;
```


### variable receiveQueue_

```cpp
ReceiveQueue receiveQueue_;
```


### variable sendStrand_

```cpp
boost::asio::io_service::strand sendStrand_;
```


### variable sendQueue_

```cpp
SendQueue sendQueue_;
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000