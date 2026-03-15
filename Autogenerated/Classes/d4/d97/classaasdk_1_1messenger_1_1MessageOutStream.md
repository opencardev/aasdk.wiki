---
title: aasdk::messenger::MessageOutStream

---

# aasdk::messenger::MessageOutStream






`#include <MessageOutStream.hpp>`

Inherits from [aasdk::messenger::IMessageOutStream](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md), std::enable_shared_from_this< MessageOutStream >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MessageOutStream](/Classes/d4/d97/classaasdk_1_1messenger_1_1MessageOutStream.md#function-messageoutstream)**(boost::asio::io_service & ioService, [transport::ITransport::Pointer](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#using-pointer) transport, [ICryptor::Pointer](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#typedef-pointer) cryptor) |
| | **[MessageOutStream](/Classes/d4/d97/classaasdk_1_1messenger_1_1MessageOutStream.md#function-messageoutstream)**(const [MessageOutStream](/Classes/d4/d97/classaasdk_1_1messenger_1_1MessageOutStream.md) & ) =delete |
| [MessageOutStream](/Classes/d4/d97/classaasdk_1_1messenger_1_1MessageOutStream.md) & | **[operator=](/Classes/d4/d97/classaasdk_1_1messenger_1_1MessageOutStream.md#function-operator=)**(const [MessageOutStream](/Classes/d4/d97/classaasdk_1_1messenger_1_1MessageOutStream.md) & ) =delete |
| void | **[stream](/Classes/d4/d97/classaasdk_1_1messenger_1_1MessageOutStream.md#function-stream)**([Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

## Additional inherited members

**Public Types inherited from [aasdk::messenger::IMessageOutStream](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMessageOutStream](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md) > | **[Pointer](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md#typedef-pointer)**  |

**Public Functions inherited from [aasdk::messenger::IMessageOutStream](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IMessageOutStream](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md#function-imessageoutstream)**() =default |
| virtual | **[~IMessageOutStream](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md#function-~imessageoutstream)**() =default |


## Public Functions Documentation

### function MessageOutStream

```cpp
MessageOutStream(
    boost::asio::io_service & ioService,
    transport::ITransport::Pointer transport,
    ICryptor::Pointer cryptor
)
```


### function MessageOutStream

```cpp
MessageOutStream(
    const MessageOutStream & 
) =delete
```


### function operator=

```cpp
MessageOutStream & operator=(
    const MessageOutStream & 
) =delete
```


### function stream

```cpp
void stream(
    Message::Pointer message,
    SendPromise::Pointer promise
) override
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000