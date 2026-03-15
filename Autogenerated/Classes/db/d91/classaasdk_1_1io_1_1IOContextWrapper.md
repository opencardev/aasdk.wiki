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
| template <typename CompletionHandlerType \> <br>void | **[post](/Classes/db/d91/classaasdk_1_1io_1_1IOContextWrapper.md#function-post)**(CompletionHandlerType && handler) |
| template <typename CompletionHandlerType \> <br>void | **[dispatch](/Classes/db/d91/classaasdk_1_1io_1_1IOContextWrapper.md#function-dispatch)**(CompletionHandlerType && handler) |
| void | **[reset](/Classes/db/d91/classaasdk_1_1io_1_1IOContextWrapper.md#function-reset)**() |
| bool | **[isActive](/Classes/db/d91/classaasdk_1_1io_1_1IOContextWrapper.md#function-isactive)**() const |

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
template <typename CompletionHandlerType >
inline void post(
    CompletionHandlerType && handler
)
```


### function dispatch

```cpp
template <typename CompletionHandlerType >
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

Updated on 2026-03-15 at 09:02:41 +0000