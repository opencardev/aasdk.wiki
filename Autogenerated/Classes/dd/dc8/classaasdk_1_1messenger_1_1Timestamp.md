---
title: aasdk::messenger::Timestamp

---

# aasdk::messenger::Timestamp






`#include <Timestamp.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef uint64_t | **[ValueType](/Classes/dd/dc8/classaasdk_1_1messenger_1_1Timestamp.md#typedef-valuetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Timestamp](/Classes/dd/dc8/classaasdk_1_1messenger_1_1Timestamp.md#function-timestamp)**([ValueType](/Classes/dd/dc8/classaasdk_1_1messenger_1_1Timestamp.md#typedef-valuetype) stamp) |
| | **[Timestamp](/Classes/dd/dc8/classaasdk_1_1messenger_1_1Timestamp.md#function-timestamp)**(const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) |
| [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) | **[getData](/Classes/dd/dc8/classaasdk_1_1messenger_1_1Timestamp.md#function-getdata)**() const |
| [ValueType](/Classes/dd/dc8/classaasdk_1_1messenger_1_1Timestamp.md#typedef-valuetype) | **[getValue](/Classes/dd/dc8/classaasdk_1_1messenger_1_1Timestamp.md#function-getvalue)**() const |

## Public Types Documentation

### typedef ValueType

```cpp
typedef uint64_t aasdk::messenger::Timestamp::ValueType;
```


## Public Functions Documentation

### function Timestamp

```cpp
Timestamp(
    ValueType stamp
)
```


### function Timestamp

```cpp
Timestamp(
    const common::DataConstBuffer & buffer
)
```


### function getData

```cpp
common::Data getData() const
```


### function getValue

```cpp
ValueType getValue() const
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000