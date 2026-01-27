---
title: aasdk::messenger::ICryptor

---

# aasdk::messenger::ICryptor






`#include <ICryptor.hpp>`

Inherited by [aasdk::messenger::Cryptor](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [ICryptor](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md) > | **[Pointer](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ICryptor](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-icryptor)**() =default |
| virtual | **[~ICryptor](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-~icryptor)**() =default |
| virtual void | **[init](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-init)**() =0 |
| virtual void | **[deinit](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-deinit)**() =0 |
| virtual bool | **[doHandshake](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-dohandshake)**() =0 |
| virtual size_t | **[encrypt](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-encrypt)**([common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & output, const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) =0 |
| virtual size_t | **[decrypt](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-decrypt)**([common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & output, const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer, int length) =0 |
| virtual [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) | **[readHandshakeBuffer](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-readhandshakebuffer)**() =0 |
| virtual void | **[writeHandshakeBuffer](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-writehandshakebuffer)**(const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) =0 |
| virtual bool | **[isActive](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-isactive)**() const =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<ICryptor> aasdk::messenger::ICryptor::Pointer;
```


## Public Functions Documentation

### function ICryptor

```cpp
ICryptor() =default
```


### function ~ICryptor

```cpp
virtual ~ICryptor() =default
```


### function init

```cpp
virtual void init() =0
```


**Reimplemented by**: [aasdk::messenger::Cryptor::init](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-init)


### function deinit

```cpp
virtual void deinit() =0
```


**Reimplemented by**: [aasdk::messenger::Cryptor::deinit](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-deinit)


### function doHandshake

```cpp
virtual bool doHandshake() =0
```


**Reimplemented by**: [aasdk::messenger::Cryptor::doHandshake](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-dohandshake)


### function encrypt

```cpp
virtual size_t encrypt(
    common::Data & output,
    const common::DataConstBuffer & buffer
) =0
```


**Reimplemented by**: [aasdk::messenger::Cryptor::encrypt](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-encrypt)


### function decrypt

```cpp
virtual size_t decrypt(
    common::Data & output,
    const common::DataConstBuffer & buffer,
    int length
) =0
```


**Reimplemented by**: [aasdk::messenger::Cryptor::decrypt](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-decrypt)


### function readHandshakeBuffer

```cpp
virtual common::Data readHandshakeBuffer() =0
```


**Reimplemented by**: [aasdk::messenger::Cryptor::readHandshakeBuffer](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-readhandshakebuffer)


### function writeHandshakeBuffer

```cpp
virtual void writeHandshakeBuffer(
    const common::DataConstBuffer & buffer
) =0
```


**Reimplemented by**: [aasdk::messenger::Cryptor::writeHandshakeBuffer](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-writehandshakebuffer)


### function isActive

```cpp
virtual bool isActive() const =0
```


**Reimplemented by**: [aasdk::messenger::Cryptor::isActive](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-isactive)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000