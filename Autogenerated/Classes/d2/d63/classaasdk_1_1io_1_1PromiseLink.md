---
title: aasdk::io::PromiseLink

---

# aasdk::io::PromiseLink



 [More...](#detailed-description)


`#include <PromiseLink.hpp>`

Inherits from std::enable_shared_from_this< PromiseLink< void, void > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [PromiseLink](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md)< [SourceResolveArgumentType](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#function-forward), [DestinationResolveArgumentType](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#function-forward) > > | **[Pointer](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#using-pointer)**  |
| using std::function< [DestinationResolveArgumentType](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#function-forward)([SourceResolveArgumentType](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#function-forward))> | **[TransformFunctor](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#using-transformfunctor)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PromiseLink](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#function-promiselink)**([typename](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#function-forward)[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [DestinationResolveArgumentType](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#function-forward) >[::Pointer](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#using-pointer) promise, [TransformFunctor](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#using-transformfunctor) transformFunctor) |
| void | **[forward](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#function-forward)**([Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< SourceResolveArgumentType > & source, typename [Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< DestinationResolveArgumentType >[::Pointer](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#using-pointer) destination, [TransformFunctor](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md#using-transformfunctor) transformFunctor =[](SourceResolveArgumentType &&argument) { return std::move(argument);}) |

## Detailed Description

```cpp
template <typenameSourceResolveArgumentType  =void,
typenameDestinationResolveArgumentType  =void>
class aasdk::io::PromiseLink;
```

## Public Types Documentation

### using Pointer

```cpp
using aasdk::io::PromiseLink< SourceResolveArgumentType, DestinationResolveArgumentType >::Pointer =  std::shared_ptr<PromiseLink<SourceResolveArgumentType, DestinationResolveArgumentType> >;
```


### using TransformFunctor

```cpp
using aasdk::io::PromiseLink< SourceResolveArgumentType, DestinationResolveArgumentType >::TransformFunctor =  std::function<DestinationResolveArgumentType(SourceResolveArgumentType)>;
```


## Public Functions Documentation

### function PromiseLink

```cpp
inline PromiseLink(
    typenamePromise< DestinationResolveArgumentType >::Pointer promise,
    TransformFunctor transformFunctor
)
```


### function forward

```cpp
static inline void forward(
    Promise< SourceResolveArgumentType > & source,
    typename Promise< DestinationResolveArgumentType >::Pointer destination,
    TransformFunctor transformFunctor =[](SourceResolveArgumentType &&argument) { return std::move(argument);}
)
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000