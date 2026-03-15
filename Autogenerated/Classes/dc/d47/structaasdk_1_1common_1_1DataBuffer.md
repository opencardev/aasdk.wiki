---
title: aasdk::common::DataBuffer

---

# aasdk::common::DataBuffer






`#include <Data.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md#function-databuffer)**() |
| | **[DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md#function-databuffer)**(Data::value_type * _data, Data::size_type _size, Data::size_type offset =0) |
| | **[DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md#function-databuffer)**(void * _data, Data::size_type _size, Data::size_type offset =0) |
| | **[DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md#function-databuffer)**([Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & _data, Data::size_type offset =0) |
| bool | **[operator==](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md#function-operator==)**(const std::nullptr_t & ) const |
| bool | **[operator==](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md#function-operator==)**(const [DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) & buffer) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| Data::value_type * | **[data](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md#variable-data)**  |
| Data::size_type | **[size](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md#variable-size)**  |

## Public Functions Documentation

### function DataBuffer

```cpp
DataBuffer()
```


### function DataBuffer

```cpp
DataBuffer(
    Data::value_type * _data,
    Data::size_type _size,
    Data::size_type offset =0
)
```


### function DataBuffer

```cpp
DataBuffer(
    void * _data,
    Data::size_type _size,
    Data::size_type offset =0
)
```


### function DataBuffer

```cpp
explicit DataBuffer(
    Data & _data,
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
    const DataBuffer & buffer
) const
```


## Public Attributes Documentation

### variable data

```cpp
Data::value_type * data;
```


### variable size

```cpp
Data::size_type size;
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000