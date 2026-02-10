---
title: aasdk::messenger::IMessageOutStream

---

# aasdk::messenger::IMessageOutStream






`#include <IMessageOutStream.hpp>`

Inherited by [aasdk::messenger::MessageOutStream](/Classes/d4/d97/classaasdk_1_1messenger_1_1MessageOutStream.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMessageOutStream](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md) > | **[Pointer](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IMessageOutStream](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md#function-imessageoutstream)**() =default |
| virtual | **[~IMessageOutStream](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md#function-~imessageoutstream)**() =default |
| virtual void | **[stream](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md#function-stream)**([Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IMessageOutStream> aasdk::messenger::IMessageOutStream::Pointer;
```


## Public Functions Documentation

### function IMessageOutStream

```cpp
IMessageOutStream() =default
```


### function ~IMessageOutStream

```cpp
virtual ~IMessageOutStream() =default
```


### function stream

```cpp
virtual void stream(
    Message::Pointer message,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000