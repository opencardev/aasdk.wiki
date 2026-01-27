---
title: aasdk::io::Promise< void, void >

---

# aasdk::io::Promise< void, void >






`#include <Promise.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::function< [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)()> | **[ResolveHandler](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#using-resolvehandler)**  |
| using std::function< [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)()> | **[RejectHandler](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#using-rejecthandler)**  |
| using std::shared_ptr< [Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) > | **[Pointer](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#using-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Promise](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#function-promise)**([const](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) & ) =delete |
| [Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) & | **[operator=](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#function-operator=)**([const](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) & ) =delete |
| | **[Promise](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#function-promise)**(boost::asio::io_service & ioService) |
| | **[Promise](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#function-promise)**(boost::asio::io_service::strand & strand) |
| [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[then](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#function-then)**([ResolveHandler](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#using-resolvehandler) resolveHandler, [RejectHandler](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#using-rejecthandler) rejectHandler =[RejectHandler](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#using-rejecthandler)()) |
| [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[resolve](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#function-resolve)**() |
| [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[reject](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#function-reject)**() |
| [Pointer](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#using-pointer) | **[defer](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#function-defer)**(boost::asio::io_service & ioService) |
| [Pointer](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#using-pointer) | **[defer](/Classes/d3/d86/classaasdk_1_1io_1_1Promise_3_01void_00_01void_01_4.md#function-defer)**(boost::asio::io_service::strand & strand) |

## Public Types Documentation

### using ResolveHandler

```cpp
using aasdk::io::Promise< void, void >::ResolveHandler =  std::function<void()>;
```


### using RejectHandler

```cpp
using aasdk::io::Promise< void, void >::RejectHandler =  std::function<void()>;
```


### using Pointer

```cpp
using aasdk::io::Promise< void, void >::Pointer =  std::shared_ptr<Promise>;
```


## Public Functions Documentation

### function Promise

```cpp
Promise(
    constPromise & 
) =delete
```


### function operator=

```cpp
Promise & operator=(
    constPromise & 
) =delete
```


### function Promise

```cpp
inline explicit Promise(
    boost::asio::io_service & ioService
)
```


### function Promise

```cpp
inline explicit Promise(
    boost::asio::io_service::strand & strand
)
```


### function then

```cpp
inline void then(
    ResolveHandler resolveHandler,
    RejectHandler rejectHandler =RejectHandler()
)
```


### function resolve

```cpp
inline void resolve()
```


### function reject

```cpp
inline void reject()
```


### function defer

```cpp
static inline Pointer defer(
    boost::asio::io_service & ioService
)
```


### function defer

```cpp
static inline Pointer defer(
    boost::asio::io_service::strand & strand
)
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000