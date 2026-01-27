---
title: aasdk::io::Promise

---

# aasdk::io::Promise



 [More...](#detailed-description)


`#include <Promise.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| using [ResolveArgumentType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[ValueType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-valuetype)**  |
| using [ErrorArgumentType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[ErrorType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-errortype)**  |
| using std::function< [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)([ResolveArgumentType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md))> | **[ResolveHandler](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-resolvehandler)**  |
| using std::function< [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)([ErrorArgumentType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md))> | **[RejectHandler](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-rejecthandler)**  |
| using std::shared_ptr< [Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) > | **[Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise)**([const](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) & ) =delete |
| [Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) & | **[operator=](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-operator=)**([const](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) & ) =delete |
| | **[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise)**(boost::asio::io_service & ioService) |
| | **[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise)**(boost::asio::io_service::strand & strand) |
| [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[then](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-then)**([ResolveHandler](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-resolvehandler) resolveHandler, [RejectHandler](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-rejecthandler) rejectHandler =[RejectHandler](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-rejecthandler)()) |
| [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[resolve](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-resolve)**([ResolveArgumentType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) argument) |
| [void](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) | **[reject](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-reject)**([ErrorArgumentType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) error) |
| [Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[defer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-defer)**(boost::asio::io_service & ioService) |
| [Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[defer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-defer)**(boost::asio::io_service::strand & strand) |

## Detailed Description

```cpp
template <typenameResolveArgumentType ,
typenameErrorArgumentType  =error::Error>
class aasdk::io::Promise;
```

## Public Types Documentation

### using ValueType

```cpp
using aasdk::io::Promise< ResolveArgumentType, ErrorArgumentType >::ValueType =  ResolveArgumentType;
```


### using ErrorType

```cpp
using aasdk::io::Promise< ResolveArgumentType, ErrorArgumentType >::ErrorType =  ErrorArgumentType;
```


### using ResolveHandler

```cpp
using aasdk::io::Promise< ResolveArgumentType, ErrorArgumentType >::ResolveHandler =  std::function<void(ResolveArgumentType)>;
```


### using RejectHandler

```cpp
using aasdk::io::Promise< ResolveArgumentType, ErrorArgumentType >::RejectHandler =  std::function<void(ErrorArgumentType)>;
```


### using Pointer

```cpp
using aasdk::io::Promise< ResolveArgumentType, ErrorArgumentType >::Pointer =  std::shared_ptr<Promise>;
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
inline void reject(
    ErrorArgumentType error
)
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