---
title: aasdk::error::Error

---

# aasdk::error::Error






`#include <Error.hpp>`

Inherits from std::exception

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md#function-error)**() |
| | **[Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md#function-error)**([ErrorCode](/Namespaces/d8/d4f/namespaceaasdk_1_1error.md#enum-errorcode) code, uint32_t nativeCode =0, std::string information ="") |
| [ErrorCode](/Namespaces/d8/d4f/namespaceaasdk_1_1error.md#enum-errorcode) | **[getCode](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md#function-getcode)**() const |
| uint32_t | **[getNativeCode](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md#function-getnativecode)**() const |
| const char * | **[what](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md#function-what)**() const override |
| bool | **[operator!](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md#function-operator!)**() const |
| bool | **[operator==](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md#function-operator==)**(const [Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & other) const |
| bool | **[operator==](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md#function-operator==)**(const [ErrorCode](/Namespaces/d8/d4f/namespaceaasdk_1_1error.md#enum-errorcode) & code) const |
| bool | **[operator!=](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md#function-operator!=)**(const [ErrorCode](/Namespaces/d8/d4f/namespaceaasdk_1_1error.md#enum-errorcode) & code) const |

## Public Functions Documentation

### function Error

```cpp
Error()
```


### function Error

```cpp
Error(
    ErrorCode code,
    uint32_t nativeCode =0,
    std::string information =""
)
```


### function getCode

```cpp
ErrorCode getCode() const
```


### function getNativeCode

```cpp
uint32_t getNativeCode() const
```


### function what

```cpp
const char * what() const override
```


### function operator!

```cpp
bool operator!() const
```


### function operator==

```cpp
bool operator==(
    const Error & other
) const
```


### function operator==

```cpp
bool operator==(
    const ErrorCode & code
) const
```


### function operator!=

```cpp
bool operator!=(
    const ErrorCode & code
) const
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000