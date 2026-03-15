---
title: aasdk::common::DataConstBuffer

---

# aasdk::common::DataConstBuffer






`#include <Data.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md#function-dataconstbuffer)**() |
| | **[DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md#function-dataconstbuffer)**(const [DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) & other) |
| | **[DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md#function-dataconstbuffer)**(const Data::value_type * _data, Data::size_type _size, Data::size_type offset =0) |
| | **[DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md#function-dataconstbuffer)**(const void * _data, Data::size_type _size, Data::size_type offset =0) |
| | **[DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md#function-dataconstbuffer)**(const [Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & _data, Data::size_type offset =0) |
| bool | **[operator==](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md#function-operator==)**(const std::nullptr_t & ) const |
| bool | **[operator==](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md#function-operator==)**(const [DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Data::value_type * | **[cdata](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md#variable-cdata)**  |
| Data::size_type | **[size](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md#variable-size)**  |

## Public Functions Documentation

### function DataConstBuffer

```cpp
DataConstBuffer()
```


### function DataConstBuffer

```cpp
explicit DataConstBuffer(
    const DataBuffer & other
)
```


### function DataConstBuffer

```cpp
DataConstBuffer(
    const Data::value_type * _data,
    Data::size_type _size,
    Data::size_type offset =0
)
```


### function DataConstBuffer

```cpp
DataConstBuffer(
    const void * _data,
    Data::size_type _size,
    Data::size_type offset =0
)
```


### function DataConstBuffer

```cpp
explicit DataConstBuffer(
    const Data & _data,
    Data::size_type offset =0
)
```


### function operator==

```cpp
bool operator==(
    const std::nullptr_t & 
) const
```


### function operator==

```cpp
bool operator==(
    const DataConstBuffer & buffer
) const
```


## Public Attributes Documentation

### variable cdata

```cpp
const Data::value_type * cdata;
```


### variable size

```cpp
Data::size_type size;
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000