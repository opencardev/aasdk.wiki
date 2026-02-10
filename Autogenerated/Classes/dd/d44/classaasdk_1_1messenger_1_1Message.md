---
title: aasdk::messenger::Message

---

# aasdk::messenger::Message






`#include <Message.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md) > | **[Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-message)**(const [Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md) & ) =delete |
| [Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md) & | **[operator=](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-operator=)**(const [Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md) & ) =delete |
| | **[Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-message)**([ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId, [EncryptionType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-encryptiontype) encryptionType, [MessageType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-messagetype) type) |
| | **[Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-message)**([Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md) && other) |
| [Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md) & | **[operator=](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-operator=)**([Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md) && other) |
| [ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[getChannelId](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-getchannelid)**() const |
| [EncryptionType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-encryptiontype) | **[getEncryptionType](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-getencryptiontype)**() const |
| [MessageType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-messagetype) | **[getType](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-gettype)**() const |
| [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & | **[getPayload](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-getpayload)**() |
| const [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & | **[getPayload](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-getpayload)**() const |
| void | **[insertPayload](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-insertpayload)**(const [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & payload) |
| void | **[insertPayload](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-insertpayload)**(const google::protobuf::Message & message) |
| void | **[insertPayload](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-insertpayload)**(const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) |
| void | **[insertPayload](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#function-insertpayload)**([common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) & buffer) |

## Public Types Documentation

### using Pointer

```cpp
using aasdk::messenger::Message::Pointer =  std::shared_ptr<Message>;
```


## Public Functions Documentation

### function Message

```cpp
Message(
    const Message & 
) =delete
```


### function operator=

```cpp
Message & operator=(
    const Message & 
) =delete
```


### function Message

```cpp
Message(
    ChannelId channelId,
    EncryptionType encryptionType,
    MessageType type
)
```


### function Message

```cpp
Message(
    Message && other
)
```


### function operator=

```cpp
Message & operator=(
    Message && other
)
```


### function getChannelId

```cpp
ChannelId getChannelId() const
```


### function getEncryptionType

```cpp
EncryptionType getEncryptionType() const
```


### function getType

```cpp
MessageType getType() const
```


### function getPayload

```cpp
common::Data & getPayload()
```


### function getPayload

```cpp
const common::Data & getPayload() const
```


### function insertPayload

```cpp
void insertPayload(
    const common::Data & payload
)
```


### function insertPayload

```cpp
void insertPayload(
    const google::protobuf::Message & message
)
```


### function insertPayload

```cpp
void insertPayload(
    const common::DataConstBuffer & buffer
)
```


### function insertPayload

```cpp
void insertPayload(
    common::DataBuffer & buffer
)
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000