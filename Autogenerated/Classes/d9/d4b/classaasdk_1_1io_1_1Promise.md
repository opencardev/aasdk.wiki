---
title: aasdk::io::Promise

---

# aasdk::io::Promise



 [More...](#detailed-description)


`#include <Promise.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| using ResolveArgumentType | **[ValueType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-valuetype)**  |
| using ErrorArgumentType | **[ErrorType](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-errortype)**  |
| using std::function< void(ResolveArgumentType)> | **[ResolveHandler](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-resolvehandler)**  |
| using std::function< void(ErrorArgumentType)> | **[RejectHandler](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-rejecthandler)**  |
| using std::shared_ptr< [Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) > | **[Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise)**(const [Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) & ) =delete |
| [Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) & | **[operator=](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-operator=)**(const [Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md) & ) =delete |
| | **[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise)**(boost::asio::io_service & ioService) |
| | **[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-promise)**(boost::asio::io_service::strand & strand) |
| void | **[then](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-then)**([ResolveHandler](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-resolvehandler) resolveHandler, [RejectHandler](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-rejecthandler) rejectHandler =[RejectHandler](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-rejecthandler)()) |
| void | **[resolve](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-resolve)**(ResolveArgumentType argument) |
| void | **[reject](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-reject)**(ErrorArgumentType error) |
| [Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[defer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-defer)**(boost::asio::io_service & ioService) |
| [Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[defer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#function-defer)**(boost::asio::io_service::strand & strand) |

## Detailed Description

```cpp
template <typename ResolveArgumentType ,
typename ErrorArgumentType  =error::Error>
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
    const Promise & 
) =delete
```


### function operator=

```cpp
Promise & operator=(
    const Promise & 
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

Updated on 2026-03-15 at 09:02:41 +0000