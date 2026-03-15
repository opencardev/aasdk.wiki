---
title: aasdk::messenger::IMessageInStream

---

# aasdk::messenger::IMessageInStream






`#include <IMessageInStream.hpp>`

Inherited by [aasdk::messenger::MessageInStream](/Classes/d0/d61/classaasdk_1_1messenger_1_1MessageInStream.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IMessageInStream](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md) > | **[Pointer](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IMessageInStream](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md#function-imessageinstream)**() =default |
| virtual | **[~IMessageInStream](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md#function-~imessageinstream)**() =default |
| virtual void | **[startReceive](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md#function-startreceive)**([ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IMessageInStream> aasdk::messenger::IMessageInStream::Pointer;
```


## Public Functions Documentation

### function IMessageInStream

```cpp
IMessageInStream() =default
```


### function ~IMessageInStream

```cpp
virtual ~IMessageInStream() =default
```


### function startReceive

```cpp
virtual void startReceive(
    ReceivePromise::Pointer promise
) =0
```


**Reimplemented by**: [aasdk::messenger::MessageInStream::startReceive](/Classes/d0/d61/classaasdk_1_1messenger_1_1MessageInStream.md#function-startreceive)


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000