---
title: aasdk::messenger::FrameHeader

---

# aasdk::messenger::FrameHeader






`#include <FrameHeader.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FrameHeader](/Classes/d9/d2c/classaasdk_1_1messenger_1_1FrameHeader.md#function-frameheader)**(const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) |
| | **[FrameHeader](/Classes/d9/d2c/classaasdk_1_1messenger_1_1FrameHeader.md#function-frameheader)**([ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId, [FrameType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-frametype) frameType, [EncryptionType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-encryptiontype) encryptionType, [MessageType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-messagetype) messageType) |
| [ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[getChannelId](/Classes/d9/d2c/classaasdk_1_1messenger_1_1FrameHeader.md#function-getchannelid)**() const |
| [FrameType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-frametype) | **[getType](/Classes/d9/d2c/classaasdk_1_1messenger_1_1FrameHeader.md#function-gettype)**() const |
| [EncryptionType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-encryptiontype) | **[getEncryptionType](/Classes/d9/d2c/classaasdk_1_1messenger_1_1FrameHeader.md#function-getencryptiontype)**() const |
| [MessageType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-messagetype) | **[getMessageType](/Classes/d9/d2c/classaasdk_1_1messenger_1_1FrameHeader.md#function-getmessagetype)**() const |
| [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) | **[getData](/Classes/d9/d2c/classaasdk_1_1messenger_1_1FrameHeader.md#function-getdata)**() const |
| constexpr size_t | **[getSizeOf](/Classes/d9/d2c/classaasdk_1_1messenger_1_1FrameHeader.md#function-getsizeof)**() |

## Public Functions Documentation

### function FrameHeader

```cpp
FrameHeader(
    const common::DataConstBuffer & buffer
)
```


### function FrameHeader

```cpp
FrameHeader(
    ChannelId channelId,
    FrameType frameType,
    EncryptionType encryptionType,
    MessageType messageType
)
```


### function getChannelId

```cpp
ChannelId getChannelId() const
```


### function getType

```cpp
FrameType getType() const
```


### function getEncryptionType

```cpp
EncryptionType getEncryptionType() const
```


### function getMessageType

```cpp
MessageType getMessageType() const
```


### function getData

```cpp
common::Data getData() const
```


### function getSizeOf

```cpp
static inline constexpr size_t getSizeOf()
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000