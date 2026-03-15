---
title: aasdk::messenger::Messenger
summary: Multiplexes bidirectional Android Auto protocol messages across logical channels. 

---

# aasdk::messenger::Messenger



Multiplexes bidirectional Android Auto protocol messages across logical channels.  [More...](#detailed-description)


`#include <Messenger.hpp>`

Inherits from [aasdk::messenger::IMessenger](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md), std::enable_shared_from_this< Messenger >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Messenger](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md#function-messenger)**(boost::asio::io_service & ioService, [IMessageInStream::Pointer](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md#typedef-pointer) messageInStream, [IMessageOutStream::Pointer](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md#typedef-pointer) messageOutStream)<br>Construct a [Messenger](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md) with input and output streams.  |
| | **[Messenger](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md#function-messenger)**(const [Messenger](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md) & ) =delete |
| [Messenger](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md) & | **[operator=](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md#function-operator=)**(const [Messenger](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md) & ) =delete |
| virtual void | **[enqueueReceive](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md#function-enqueuereceive)**([ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId, [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override<br>Enqueue a receive operation on a specific channel.  |
| void | **[enqueueSend](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md#function-enqueuesend)**([Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override<br>Enqueue a message to send on a channel.  |
| virtual void | **[stop](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md#function-stop)**() override<br>Gracefully stop the messenger and reject all pending operations.  |

## Additional inherited members

**Public Types inherited from [aasdk::messenger::IMessenger](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMessenger](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md) > | **[Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer)**  |

**Public Functions inherited from [aasdk::messenger::IMessenger](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IMessenger](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#function-imessenger)**() =default |
| virtual | **[~IMessenger](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#function-~imessenger)**() =default |


## Detailed Description

```cpp
class aasdk::messenger::Messenger;
```

Multiplexes bidirectional Android Auto protocol messages across logical channels. 

The [Messenger](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md) is the core message router in AASDK. It receives raw protocol frames from an [IMessageInStream](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md) (USB or TCP), demultiplexes them by channel ID into per-channel receive queues, manages send queuing, and multiplexes sends back to [IMessageOutStream](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md). Manages asynchronous Promise resolution for each operation.

Android Auto protocol multiplexes up to 8 channels (0-7) over a single transport:

* Channel 0: Control (handshake, version negotiation)
* Channel 1: Bluetooth (phone calls, pairing)
* Channel 2: Media (Spotify, YouTube Music)
* Channel 3: Navigation (Google Maps, Waze)
* Channels 4-7: Additional services

Thread Safety: receiveStrand_ serialises receive operations; sendStrand_ serialises send operations. Safe to call enqueueReceive/enqueueSend/stop from any thread. 

## Public Functions Documentation

### function Messenger

```cpp
Messenger(
    boost::asio::io_service & ioService,
    IMessageInStream::Pointer messageInStream,
    IMessageOutStream::Pointer messageOutStream
)
```

Construct a [Messenger](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md) with input and output streams. 

**Parameters**: 

  * **ioService** Boost ASIO io_service for async operations; must outlive [Messenger](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md)
  * **messageInStream** Source of incoming protocol frames (typically from Transport) 
  * **messageOutStream** Sink for outgoing protocol frames (typically to Transport)



Note: Constructor does not start message handling. Callers must invoke enqueueReceive/enqueueSend methods to begin. InStream is typically started separately to begin receiving frames. 


### function Messenger

```cpp
Messenger(
    const Messenger & 
) =delete
```


### function operator=

```cpp
Messenger & operator=(
    const Messenger & 
) =delete
```


### function enqueueReceive

```cpp
virtual void enqueueReceive(
    ChannelId channelId,
    ReceivePromise::Pointer promise
) override
```

Enqueue a receive operation on a specific channel. 

**Parameters**: 

  * **channelId** Channel identifier (0-7) 
  * **promise** Promise to resolve with received message 


**Reimplements**: [aasdk::messenger::IMessenger::enqueueReceive](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#function-enqueuereceive)


Asynchronous: returns immediately; promise resolves when message arrives or error occurs. Multiple [enqueueReceive()](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md#function-enqueuereceive) calls on same channel stack promises resolved in FIFO order.

Promise lifecycle:

* resolve(Message): [Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md) received on the channel
* reject(Error): Channel closed, transport disconnected, or messenger stopped


### function enqueueSend

```cpp
void enqueueSend(
    Message::Pointer message,
    SendPromise::Pointer promise
) override
```

Enqueue a message to send on a channel. 

**Parameters**: 

  * **message** [Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md) to send (includes channel ID and payload) 
  * **promise** Promise to resolve when send completes or fails 


Asynchronous: returns immediately; promise resolves when sent or error occurs. [Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md) is serialised into protocol frame(s) and queued. Send is FIFO across all channels. Multiple [enqueueSend()](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md#function-enqueuesend) calls stack in send queue.

Promise lifecycle:

* resolve(): [Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md) successfully transmitted (or queued with backpressure below threshold)
* reject(Error): Send failed (transport error, messenger stopped)


### function stop

```cpp
virtual void stop() override
```

Gracefully stop the messenger and reject all pending operations. 

**Reimplements**: [aasdk::messenger::IMessenger::stop](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#function-stop)


Stops accepting new enqueueReceive/enqueueSend calls. All outstanding promises are rejected with MESSENGER_STOPPED. Clears all queued messages, closes InStream and OutStream. Safe to call multiple times (idempotent).

Side effects:

* Any ongoing USB/TCP transfer is aborted
* Undelivered messages are dropped
* InStream/OutStream are stopped 


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000