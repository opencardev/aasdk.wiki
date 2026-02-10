---
title: aasdk::transport::ITransport
summary: Abstract interface for bidirectional data transport (USB or TCP). 

---

# aasdk::transport::ITransport



Abstract interface for bidirectional data transport (USB or TCP).  [More...](#detailed-description)


`#include <ITransport.hpp>`

Inherited by [aasdk::transport::Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md) > | **[Pointer](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#using-pointer)**  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) > | **[ReceivePromise](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#using-receivepromise)** <br>Promise type for receive operations: resolves with received data.  |
| using [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< void > | **[SendPromise](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#using-sendpromise)** <br>Promise type for send operations: resolves with void (success/failure only)  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-itransport)**() =default |
| virtual | **[~ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-~itransport)**() =default |
| virtual void | **[receive](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-receive)**(size_t size, [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0<br>Asynchronously receive up to size bytes from the transport.  |
| virtual void | **[send](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-send)**([common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) data, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0<br>Asynchronously send data to the transport.  |
| virtual void | **[stop](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-stop)**() =0<br>Stop the transport and reject all pending operations.  |

## Detailed Description

```cpp
class aasdk::transport::ITransport;
```

Abstract interface for bidirectional data transport (USB or TCP). 

[ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md) provides the low-level abstraction for sending and receiving raw protocol data over a physical or virtual transport (USB, TCP). Implementations handle the platform-specific details of hardware communication while providing a consistent async Promise-based interface.

Typical async lifecycle (USB example, ~60ms): T+0ms device.connect() -> USB layer establishes endpoint T+10ms [Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md) created with USB endpoints T+20ms receive(1024, promise1) called T+50ms [phone sends auth frame] T+60ms promise1->resolve(authData) - callback invoked T+70ms send(responseData, promise2) queued T+80ms [USB transfer completes] T+85ms promise2->resolve() - callback invoked

Thread Safety: All methods are async and callback-based. Internal synchronization ensures that callbacks are safe to call from any thread. Multiple concurrent receive/send operations are queued and serialised.

Error Handling: If transport error occurs (cable disconnected, socket closed, timeout), any outstanding promises are rejected with an Error. After [stop()](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-stop) is called, no further operations are accepted. 

## Public Types Documentation

### using Pointer

```cpp
using aasdk::transport::ITransport::Pointer =  std::shared_ptr<ITransport>;
```


### using ReceivePromise

```cpp
using aasdk::transport::ITransport::ReceivePromise =  io::Promise<common::Data>;
```

Promise type for receive operations: resolves with received data. 

### using SendPromise

```cpp
using aasdk::transport::ITransport::SendPromise =  io::Promise<void>;
```

Promise type for send operations: resolves with void (success/failure only) 

## Public Functions Documentation

### function ITransport

```cpp
ITransport() =default
```


### function ~ITransport

```cpp
virtual ~ITransport() =default
```


### function receive

```cpp
virtual void receive(
    size_t size,
    ReceivePromise::Pointer promise
) =0
```

Asynchronously receive up to size bytes from the transport. 

**Parameters**: 

  * **size** Maximum number of bytes to receive (driver may receive less) 
  * **promise** Promise to resolve with received data ([common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data))


**Reimplemented by**: [aasdk::transport::Transport::receive](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-receive)


Returns immediately; promise resolves when data arrives or error occurs. Multiple [receive()](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-receive) calls queue promises; they resolve in FIFO order.


Promise lifecycle:

* resolve(common::Data): Data received from transport
* reject(error::Error): [Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md) error, timeout, or [stop()](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-stop) called 


### function send

```cpp
virtual void send(
    common::Data data,
    SendPromise::Pointer promise
) =0
```

Asynchronously send data to the transport. 

**Parameters**: 

  * **data** Payload to transmit (std::vector<uint8_t>) 
  * **promise** Promise to resolve when send completes


Returns immediately; promise resolves when data sent or error occurs. Data is buffered internally; caller should not modify data after calling. Multiple [send()](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-send) calls queue; they are serialised and sent in FIFO order.


Promise lifecycle:

* resolve(): Data successfully transmitted
* reject(error::Error): [Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md) error, send queue overflow, or [stop()](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-stop) called 


### function stop

```cpp
virtual void stop() =0
```

Stop the transport and reject all pending operations. 

**Reimplemented by**: [aasdk::transport::TCPTransport::stop](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md#function-stop), [aasdk::transport::USBTransport::stop](/Classes/db/df3/classaasdk_1_1transport_1_1USBTransport.md#function-stop)


Gracefully shuts down the transport. All outstanding receive/send promises are rejected with TRANSPORT_STOPPED. Subsequent receive/send calls are rejected. Safe to call multiple times (idempotent). 


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000