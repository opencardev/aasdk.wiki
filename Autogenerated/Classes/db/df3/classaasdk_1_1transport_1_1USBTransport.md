---
title: aasdk::transport::USBTransport
summary: Concrete ITransport implementation for USB bulk transfer communication. 

---

# aasdk::transport::USBTransport



Concrete [ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md) implementation for USB bulk transfer communication.  [More...](#detailed-description)


`#include <USBTransport.hpp>`

Inherits from [aasdk::transport::Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md), [aasdk::transport::ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md), std::enable_shared_from_this< Transport >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[USBTransport](/Classes/db/df3/classaasdk_1_1transport_1_1USBTransport.md#function-usbtransport)**(boost::asio::io_service & ioService, [usb::IAOAPDevice::Pointer](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md#using-pointer) aoapDevice)<br>Construct a [USBTransport](/Classes/db/df3/classaasdk_1_1transport_1_1USBTransport.md) with an AOAP device handle.  |
| virtual void | **[stop](/Classes/db/df3/classaasdk_1_1transport_1_1USBTransport.md#function-stop)**() override<br>Stop USB transport and reject pending operations.  |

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
class aasdk::transport::USBTransport;
```

Concrete [ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md) implementation for USB bulk transfer communication. 

[USBTransport](/Classes/db/df3/classaasdk_1_1transport_1_1USBTransport.md) handles Android Open Accessory Protocol (AOAP) communication over USB bulk endpoints. It manages the low-level USB transfers (send/receive) using libusb, with configurable timeouts and error handling.

AOAP Protocol Overview:

* Google vendor ID: 0x18D1
* Accessory mode product ID: 0x4EE1
* Standard accessory device provides IN/OUT bulk endpoints
* Messages are framed with 4-byte length header + payload
* Each transfer can carry multiple frames or partial frames

Typical USB flow (single message lifecycle): T+0ms receive(1024, promise) queued; USB IN endpoint monitored T+10ms [Phone sends 100-byte message] T+15ms USB driver receives data on IN endpoint T+20ms [USBTransport.receiveHandler()](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md#function-receivehandler) invoked with 100 bytes T+25ms promise->resolve(100-byte data) T+30ms send(50-byte response, sendPromise) called T+35ms Data queued to USB OUT endpoint T+50ms USB driver sends data T+55ms sendHandler() invoked; 50 bytes confirmed sent T+60ms sendPromise->resolve()

Timeouts:

* Send timeout: 10 seconds (cSendTimeoutMs = 10000)
* Receive timeout: Infinite (cReceiveTimeoutMs = 0)

Error Recovery:

* If USB transfer fails (cable unplugged, device reset), [stop()](/Classes/db/df3/classaasdk_1_1transport_1_1USBTransport.md#function-stop) is called
* All pending receive/send promises are rejected with TRANSPORT_ERROR
* Connection recovery is handled by application (reconnect via IUSBHub)

Thread Safety: Inherits from [Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md) base class. All receive/send operations are serialised; safe to call from any thread. 

## Public Functions Documentation

### function USBTransport

```cpp
USBTransport(
    boost::asio::io_service & ioService,
    usb::IAOAPDevice::Pointer aoapDevice
)
```

Construct a [USBTransport](/Classes/db/df3/classaasdk_1_1transport_1_1USBTransport.md) with an AOAP device handle. 

**Parameters**: 

  * **ioService** Boost ASIO io_service for async operations 
  * **aoapDevice** AOAP device handle (from IUSBHub discovery)



Note: ioService must outlive the [USBTransport](/Classes/db/df3/classaasdk_1_1transport_1_1USBTransport.md) instance. 


### function stop

```cpp
virtual void stop() override
```

Stop USB transport and reject pending operations. 

**Reimplements**: [aasdk::transport::ITransport::stop](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#function-stop)


Closes USB endpoints and cancels any in-flight transfers. All pending receive/send promises are rejected. 


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000