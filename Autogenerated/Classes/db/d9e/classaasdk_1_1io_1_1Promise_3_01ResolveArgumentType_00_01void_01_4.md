---
title: aasdk::io::Promise< ResolveArgumentType, void >

---

# aasdk::io::Promise< ResolveArgumentType, void >



 [More...](#detailed-description)


`#include <Promise.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| using [ResolveArgumentType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[ValueType](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#using-valuetype)**  |
| using std::function< [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)([ResolveArgumentType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md))> | **[ResolveHandler](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#using-resolvehandler)**  |
| using std::function< [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)()> | **[RejectHandler](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#using-rejecthandler)**  |
| using std::shared_ptr< [Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) > | **[Pointer](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#using-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Promise](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#function-promise)**([const](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) & ) =delete |
| [Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) & | **[operator=](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#function-operator=)**([const](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) & ) =delete |
| | **[Promise](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#function-promise)**(boost::asio::io_service & ioService) |
| | **[Promise](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#function-promise)**(boost::asio::io_service::strand & strand) |
| [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[then](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#function-then)**([ResolveHandler](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#using-resolvehandler) resolveHandler, [RejectHandler](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#using-rejecthandler) rejectHandler =[RejectHandler](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#using-rejecthandler)()) |
| [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[resolve](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#function-resolve)**([ResolveArgumentType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) argument) |
| [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[reject](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#function-reject)**() |
| [Pointer](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#using-pointer) | **[defer](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#function-defer)**(boost::asio::io_service & ioService) |
| [Pointer](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#using-pointer) | **[defer](/Classes/db/d9e/classaasdk_1_1io_1_1Promise_3_01ResolveArgumentType_00_01void_01_4.md#function-defer)**(boost::asio::io_service::strand & strand) |

## Detailed Description

```cpp
template <typenameResolveArgumentType >
class aasdk::io::Promise< ResolveArgumentType, void >;
```

## Public Types Documentation

### using ValueType

```cpp
using aasdk::io::Promise< ResolveArgumentType, void >::ValueType =  ResolveArgumentType;
```


### using ResolveHandler

```cpp
using aasdk::io::Promise< ResolveArgumentType, void >::ResolveHandler =  std::function<void(ResolveArgumentType)>;
```


### using RejectHandler

```cpp
using aasdk::io::Promise< ResolveArgumentType, void >::RejectHandler =  std::function<void()>;
```


### using Pointer

```cpp
using aasdk::io::Promise< ResolveArgumentType, void >::Pointer =  std::shared_ptr<Promise>;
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
inline void resolve(
    ResolveArgumentType argument
)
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