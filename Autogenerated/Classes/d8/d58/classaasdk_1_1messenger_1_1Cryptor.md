---
title: aasdk::messenger::Cryptor

---

# aasdk::messenger::Cryptor






`#include <Cryptor.hpp>`

Inherits from [aasdk::messenger::ICryptor](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Cryptor](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-cryptor)**([transport::ISSLWrapper::Pointer](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#using-pointer) sslWrapper) |
| virtual void | **[init](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-init)**() override |
| virtual void | **[deinit](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-deinit)**() override |
| virtual bool | **[doHandshake](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-dohandshake)**() override |
| virtual size_t | **[encrypt](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-encrypt)**([common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & output, const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) override |
| virtual size_t | **[decrypt](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-decrypt)**([common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & output, const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer, int length) override |
| virtual [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) | **[readHandshakeBuffer](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-readhandshakebuffer)**() override |
| virtual void | **[writeHandshakeBuffer](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-writehandshakebuffer)**(const [common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) override |
| virtual bool | **[isActive](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md#function-isactive)**() const override |

## Additional inherited members

**Public Types inherited from [aasdk::messenger::ICryptor](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [ICryptor](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md) > | **[Pointer](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#typedef-pointer)**  |

**Public Functions inherited from [aasdk::messenger::ICryptor](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md)**

|                | Name           |
| -------------- | -------------- |
| | **[ICryptor](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-icryptor)**() =default |
| virtual | **[~ICryptor](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-~icryptor)**() =default |


## Public Functions Documentation

### function Cryptor

```cpp
Cryptor(
    transport::ISSLWrapper::Pointer sslWrapper
)
```


### function init

```cpp
virtual void init() override
```


**Reimplements**: [aasdk::messenger::ICryptor::init](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-init)


### function deinit

```cpp
virtual void deinit() override
```


**Reimplements**: [aasdk::messenger::ICryptor::deinit](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-deinit)


### function doHandshake

```cpp
virtual bool doHandshake() override
```


**Reimplements**: [aasdk::messenger::ICryptor::doHandshake](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-dohandshake)


### function encrypt

```cpp
virtual size_t encrypt(
    common::Data & output,
    const common::DataConstBuffer & buffer
) override
```


**Reimplements**: [aasdk::messenger::ICryptor::encrypt](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-encrypt)


### function decrypt

```cpp
virtual size_t decrypt(
    common::Data & output,
    const common::DataConstBuffer & buffer,
    int length
) override
```


**Reimplements**: [aasdk::messenger::ICryptor::decrypt](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-decrypt)


### function readHandshakeBuffer

```cpp
virtual common::Data readHandshakeBuffer() override
```


**Reimplements**: [aasdk::messenger::ICryptor::readHandshakeBuffer](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-readhandshakebuffer)


### function writeHandshakeBuffer

```cpp
virtual void writeHandshakeBuffer(
    const common::DataConstBuffer & buffer
) override
```


**Reimplements**: [aasdk::messenger::ICryptor::writeHandshakeBuffer](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-writehandshakebuffer)


### function isActive

```cpp
virtual bool isActive() const override
```


**Reimplements**: [aasdk::messenger::ICryptor::isActive](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#function-isactive)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000