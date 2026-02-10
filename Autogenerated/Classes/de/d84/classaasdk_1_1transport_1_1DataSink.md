---
title: aasdk::transport::DataSink

---

# aasdk::transport::DataSink






`#include <DataSink.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DataSink](/Classes/de/d84/classaasdk_1_1transport_1_1DataSink.md#function-datasink)**() |
| [common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) | **[fill](/Classes/de/d84/classaasdk_1_1transport_1_1DataSink.md#function-fill)**() |
| void | **[commit](/Classes/de/d84/classaasdk_1_1transport_1_1DataSink.md#function-commit)**(common::Data::size_type size) |
| common::Data::size_type | **[getAvailableSize](/Classes/de/d84/classaasdk_1_1transport_1_1DataSink.md#function-getavailablesize)**() |
| [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) | **[consume](/Classes/de/d84/classaasdk_1_1transport_1_1DataSink.md#function-consume)**(common::Data::size_type size) |

## Public Functions Documentation

### function DataSink

```cpp
DataSink()
```


### function fill

```cpp
common::DataBuffer fill()
```


### function commit

```cpp
void commit(
    common::Data::size_type size
)
```


### function getAvailableSize

```cpp
common::Data::size_type getAvailableSize()
```


### function consume

```cpp
common::Data consume(
    common::Data::size_type size
)
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000