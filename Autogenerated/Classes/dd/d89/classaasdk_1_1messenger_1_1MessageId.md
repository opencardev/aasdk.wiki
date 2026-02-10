---
title: aasdk::messenger::MessageId

---

# aasdk::messenger::MessageId






`#include <MessageId.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MessageId](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md#function-messageid)**(uint16_t id) |
| | **[MessageId](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md#function-messageid)**(const [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & data) |
| [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) | **[getData](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md#function-getdata)**() const |
| uint16_t | **[getId](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md#function-getid)**() const |
| bool | **[operator>](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md#function-operator>)**(uint16_t id) const |
| bool | **[operator<](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md#function-operator<)**(uint16_t id) const |
| bool | **[operator==](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md#function-operator==)**(uint16_t id) const |
| bool | **[operator>=](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md#function-operator>=)**(uint16_t id) const |
| bool | **[operator<=](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md#function-operator<=)**(uint16_t id) const |
| [MessageId](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md) & | **[operator=](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md#function-operator=)**(uint16_t id) |
| constexpr size_t | **[getSizeOf](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md#function-getsizeof)**() |

## Public Functions Documentation

### function MessageId

```cpp
MessageId(
    uint16_t id
)
```


### function MessageId

```cpp
MessageId(
    const common::Data & data
)
```


### function getData

```cpp
common::Data getData() const
```


### function getId

```cpp
uint16_t getId() const
```


### function operator>

```cpp
bool operator>(
    uint16_t id
) const
```


### function operator<

```cpp
bool operator<(
    uint16_t id
) const
```


### function operator==

```cpp
bool operator==(
    uint16_t id
) const
```


### function operator>=

```cpp
bool operator>=(
    uint16_t id
) const
```


### function operator<=

```cpp
bool operator<=(
    uint16_t id
) const
```


### function operator=

```cpp
MessageId & operator=(
    uint16_t id
)
```


### function getSizeOf

```cpp
static inline constexpr size_t getSizeOf()
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000