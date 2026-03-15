---
title: aasdk::io::PromiseLink< void, void >

---

# aasdk::io::PromiseLink< void, void >






`#include <PromiseLink.hpp>`

Inherits from std::enable_shared_from_this< PromiseLink< void, void > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [PromiseLink](/Classes/d2/d63/classaasdk_1_1io_1_1PromiseLink.md)< [void](/Classes/d7/dec/classaasdk_1_1io_1_1PromiseLink_3_01void_00_01void_01_4.md#function-forward), [void](/Classes/d7/dec/classaasdk_1_1io_1_1PromiseLink_3_01void_00_01void_01_4.md#function-forward) > > | **[Pointer](/Classes/d7/dec/classaasdk_1_1io_1_1PromiseLink_3_01void_00_01void_01_4.md#using-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PromiseLink](/Classes/d7/dec/classaasdk_1_1io_1_1PromiseLink_3_01void_00_01void_01_4.md#function-promiselink)**([typename](/Classes/d7/dec/classaasdk_1_1io_1_1PromiseLink_3_01void_00_01void_01_4.md#function-forward)[Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [void](/Classes/d7/dec/classaasdk_1_1io_1_1PromiseLink_3_01void_00_01void_01_4.md#function-forward) >[::Pointer](/Classes/d7/dec/classaasdk_1_1io_1_1PromiseLink_3_01void_00_01void_01_4.md#using-pointer) promise) |
| void | **[forward](/Classes/d7/dec/classaasdk_1_1io_1_1PromiseLink_3_01void_00_01void_01_4.md#function-forward)**([Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< void > & source, typename [Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< void >[::Pointer](/Classes/d7/dec/classaasdk_1_1io_1_1PromiseLink_3_01void_00_01void_01_4.md#using-pointer) destination) |

## Public Types Documentation

### using Pointer

```cpp
using aasdk::io::PromiseLink< void, void >::Pointer =  std::shared_ptr<PromiseLink<void, void> >;
```


## Public Functions Documentation

### function PromiseLink

```cpp
inline PromiseLink(
    typenamePromise< void >::Pointer promise
)
```


### function forward

```cpp
static inline void forward(
    Promise< void > & source,
    typename Promise< void >::Pointer destination
)
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000