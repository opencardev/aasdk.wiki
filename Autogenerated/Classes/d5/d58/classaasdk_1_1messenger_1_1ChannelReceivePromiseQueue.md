---
title: aasdk::messenger::ChannelReceivePromiseQueue

---

# aasdk::messenger::ChannelReceivePromiseQueue






`#include <ChannelReceivePromiseQueue.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[push](/Classes/d5/d58/classaasdk_1_1messenger_1_1ChannelReceivePromiseQueue.md#function-push)**([ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId, [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) |
| [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[pop](/Classes/d5/d58/classaasdk_1_1messenger_1_1ChannelReceivePromiseQueue.md#function-pop)**([ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId) |
| bool | **[isPending](/Classes/d5/d58/classaasdk_1_1messenger_1_1ChannelReceivePromiseQueue.md#function-ispending)**([ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId) const |
| size_t | **[size](/Classes/d5/d58/classaasdk_1_1messenger_1_1ChannelReceivePromiseQueue.md#function-size)**() const |
| bool | **[empty](/Classes/d5/d58/classaasdk_1_1messenger_1_1ChannelReceivePromiseQueue.md#function-empty)**() const |
| void | **[clear](/Classes/d5/d58/classaasdk_1_1messenger_1_1ChannelReceivePromiseQueue.md#function-clear)**() |
| [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[pop](/Classes/d5/d58/classaasdk_1_1messenger_1_1ChannelReceivePromiseQueue.md#function-pop)**() |

## Public Functions Documentation

### function push

```cpp
void push(
    ChannelId channelId,
    ReceivePromise::Pointer promise
)
```


### function pop

```cpp
ReceivePromise::Pointer pop(
    ChannelId channelId
)
```


### function isPending

```cpp
bool isPending(
    ChannelId channelId
) const
```


### function size

```cpp
size_t size() const
```


### function empty

```cpp
bool empty() const
```


### function clear

```cpp
void clear()
```


### function pop

```cpp
ReceivePromise::Pointer pop()
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000