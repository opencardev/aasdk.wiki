---
title: aasdk::messenger::MessageInStream

---

# aasdk::messenger::MessageInStream






`#include <MessageInStream.hpp>`

Inherits from [aasdk::messenger::IMessageInStream](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md), std::enable_shared_from_this< MessageInStream >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MessageInStream](/Classes/d0/d61/classaasdk_1_1messenger_1_1MessageInStream.md#function-messageinstream)**(boost::asio::io_service & ioService, [transport::ITransport::Pointer](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#using-pointer) transport, [ICryptor::Pointer](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#typedef-pointer) cryptor) |
| | **[MessageInStream](/Classes/d0/d61/classaasdk_1_1messenger_1_1MessageInStream.md#function-messageinstream)**(const [MessageInStream](/Classes/d0/d61/classaasdk_1_1messenger_1_1MessageInStream.md) & ) =delete |
| [MessageInStream](/Classes/d0/d61/classaasdk_1_1messenger_1_1MessageInStream.md) & | **[operator=](/Classes/d0/d61/classaasdk_1_1messenger_1_1MessageInStream.md#function-operator=)**(const [MessageInStream](/Classes/d0/d61/classaasdk_1_1messenger_1_1MessageInStream.md) & ) =delete |
| virtual void | **[startReceive](/Classes/d0/d61/classaasdk_1_1messenger_1_1MessageInStream.md#function-startreceive)**([ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

## Additional inherited members

**Public Types inherited from [aasdk::messenger::IMessageInStream](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMessageInStream](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md) > | **[Pointer](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md#typedef-pointer)**  |

**Public Functions inherited from [aasdk::messenger::IMessageInStream](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IMessageInStream](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md#function-imessageinstream)**() =default |
| virtual | **[~IMessageInStream](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md#function-~imessageinstream)**() =default |


## Public Functions Documentation

### function MessageInStream

```cpp
MessageInStream(
    boost::asio::io_service & ioService,
    transport::ITransport::Pointer transport,
    ICryptor::Pointer cryptor
)
```


### function MessageInStream

```cpp
MessageInStream(
    const MessageInStream & 
) =delete
```


### function operator=

```cpp
MessageInStream & operator=(
    const MessageInStream & 
) =delete
```


### function startReceive

```cpp
virtual void startReceive(
    ReceivePromise::Pointer promise
) override
```


**Reimplements**: [aasdk::messenger::IMessageInStream::startReceive](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md#function-startreceive)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000