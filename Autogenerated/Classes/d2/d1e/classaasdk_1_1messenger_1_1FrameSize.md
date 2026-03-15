---
title: aasdk::messenger::FrameSize

---

# aasdk::messenger::FrameSize






`#include <FrameSize.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FrameSize](/Classes/d2/d1e/classaasdk_1_1messenger_1_1FrameSize.md#function-framesize)**(size_t frameSize, size_t totalSize) |
| | **[FrameSize](/Classes/d2/d1e/classaasdk_1_1messenger_1_1FrameSize.md#function-framesize)**(size_t frameSize) |
| | **[FrameSize](/Classes/d2/d1e/classaasdk_1_1messenger_1_1FrameSize.md#function-framesize)**(const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) |
| [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) | **[getData](/Classes/d2/d1e/classaasdk_1_1messenger_1_1FrameSize.md#function-getdata)**() const |
| size_t | **[getFrameSize](/Classes/d2/d1e/classaasdk_1_1messenger_1_1FrameSize.md#function-getframesize)**() const |
| size_t | **[getTotalSize](/Classes/d2/d1e/classaasdk_1_1messenger_1_1FrameSize.md#function-gettotalsize)**() const |
| size_t | **[getSizeOf](/Classes/d2/d1e/classaasdk_1_1messenger_1_1FrameSize.md#function-getsizeof)**([FrameSizeType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-framesizetype) type) |

## Public Functions Documentation

### function FrameSize

```cpp
FrameSize(
    size_t frameSize,
    size_t totalSize
)
```


### function FrameSize

```cpp
FrameSize(
    size_t frameSize
)
```


### function FrameSize

```cpp
FrameSize(
    const common::DataConstBuffer & buffer
)
```


### function getData

```cpp
common::Data getData() const
```


### function getFrameSize

```cpp
size_t getFrameSize() const
```


### function getTotalSize

```cpp
size_t getTotalSize() const
```


### function getSizeOf

```cpp
static size_t getSizeOf(
    FrameSizeType type
)
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000