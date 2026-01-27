---
title: aasdk::io::IOContextWrapper

---

# aasdk::io::IOContextWrapper






`#include <IOContextWrapper.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IOContextWrapper](/Classes/db/d91/classaasdk_1_1io_1_1IOContextWrapper.md#function-iocontextwrapper)**() |
| | **[IOContextWrapper](/Classes/db/d91/classaasdk_1_1io_1_1IOContextWrapper.md#function-iocontextwrapper)**(boost::asio::io_service & ioService) |
| | **[IOContextWrapper](/Classes/db/d91/classaasdk_1_1io_1_1IOContextWrapper.md#function-iocontextwrapper)**(boost::asio::io_service::strand & strand) |
| template <typenameCompletionHandlerType \> <br>[void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[post](/Classes/db/d91/classaasdk_1_1io_1_1IOContextWrapper.md#function-post)**([CompletionHandlerType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) && handler) |
| template <typenameCompletionHandlerType \> <br>[void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[dispatch](/Classes/db/d91/classaasdk_1_1io_1_1IOContextWrapper.md#function-dispatch)**([CompletionHandlerType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) && handler) |
| [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[reset](/Classes/db/d91/classaasdk_1_1io_1_1IOContextWrapper.md#function-reset)**() |
| [bool](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[isActive](/Classes/db/d91/classaasdk_1_1io_1_1IOContextWrapper.md#function-isactive)**() const |

## Public Functions Documentation

### function IOContextWrapper

```cpp
IOContextWrapper()
```


### function IOContextWrapper

```cpp
explicit IOContextWrapper(
    boost::asio::io_service & ioService
)
```


### function IOContextWrapper

```cpp
explicit IOContextWrapper(
    boost::asio::io_service::strand & strand
)
```


### function post

```cpp
template <typenameCompletionHandlerType >
inline void post(
    CompletionHandlerType && handler
)
```


### function dispatch

```cpp
template <typenameCompletionHandlerType >
inline void dispatch(
    CompletionHandlerType && handler
)
```


### function reset

```cpp
void reset()
```


### function isActive

```cpp
bool isActive() const
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000