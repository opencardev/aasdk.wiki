---
title: aasdk::transport::SSLWrapper

---

# aasdk::transport::SSLWrapper






`#include <SSLWrapper.hpp>`

Inherits from [aasdk::transport::ISSLWrapper](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SSLWrapper](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-sslwrapper)**() |
| | **[~SSLWrapper](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-~sslwrapper)**() override |
| virtual X509 * | **[readCertificate](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-readcertificate)**(const std::string & certificate) override |
| virtual EVP_PKEY * | **[readPrivateKey](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-readprivatekey)**(const std::string & privateKey) override |
| virtual const SSL_METHOD * | **[getMethod](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-getmethod)**() override |
| virtual SSL_CTX * | **[createContext](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-createcontext)**(const SSL_METHOD * method) override |
| virtual bool | **[useCertificate](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-usecertificate)**(SSL_CTX * context, X509 * certificate) override |
| virtual bool | **[usePrivateKey](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-useprivatekey)**(SSL_CTX * context, EVP_PKEY * privateKey) override |
| virtual SSL * | **[createInstance](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-createinstance)**(SSL_CTX * context) override |
| virtual bool | **[checkPrivateKey](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-checkprivatekey)**(SSL * ssl) override |
| virtual [BIOs](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#using-bios) | **[createBIOs](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-createbios)**() override |
| virtual void | **[setBIOs](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-setbios)**(SSL * ssl, const [BIOs](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#using-bios) & bIOs, size_t maxBufferSize) override |
| virtual void | **[setConnectState](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-setconnectstate)**(SSL * ssl) override |
| virtual int | **[doHandshake](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-dohandshake)**(SSL * ssl) override |
| virtual int | **[getError](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-geterror)**(SSL * ssl, int returnCode) override |
| virtual void | **[free](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-free)**(SSL * ssl) override |
| virtual void | **[free](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-free)**(SSL_CTX * context) override |
| virtual void | **[free](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-free)**(BIO * bio) override |
| virtual void | **[free](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-free)**(X509 * certificate) override |
| virtual void | **[free](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-free)**(EVP_PKEY * privateKey) override |
| virtual size_t | **[bioCtrlPending](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-bioctrlpending)**(BIO * b) override |
| virtual int | **[bioRead](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-bioread)**(BIO * b, void * data, int len) override |
| virtual int | **[bioWrite](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-biowrite)**(BIO * b, const void * data, int len) override |
| virtual int | **[getAvailableBytes](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-getavailablebytes)**(const SSL * ssl) override |
| virtual int | **[sslRead](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-sslread)**(SSL * ssl, void * buf, int num) override |
| virtual int | **[sslWrite](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-sslwrite)**(SSL * ssl, const void * buf, int num) override |

## Additional inherited members

**Public Types inherited from [aasdk::transport::ISSLWrapper](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md)**

|                | Name           |
| -------------- | -------------- |
| using std::pair< BIO *, BIO * > | **[BIOs](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#using-bios)**  |
| using std::shared_ptr< [ISSLWrapper](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md) > | **[Pointer](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#using-pointer)**  |

**Public Functions inherited from [aasdk::transport::ISSLWrapper](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md)**

|                | Name           |
| -------------- | -------------- |
| | **[ISSLWrapper](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-isslwrapper)**() =default |
| virtual | **[~ISSLWrapper](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-~isslwrapper)**() =default |


## Public Functions Documentation

### function SSLWrapper

```cpp
SSLWrapper()
```


### function ~SSLWrapper

```cpp
~SSLWrapper() override
```


### function readCertificate

```cpp
virtual X509 * readCertificate(
    const std::string & certificate
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::readCertificate](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-readcertificate)


### function readPrivateKey

```cpp
virtual EVP_PKEY * readPrivateKey(
    const std::string & privateKey
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::readPrivateKey](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-readprivatekey)


### function getMethod

```cpp
virtual const SSL_METHOD * getMethod() override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::getMethod](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-getmethod)


### function createContext

```cpp
virtual SSL_CTX * createContext(
    const SSL_METHOD * method
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::createContext](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-createcontext)


### function useCertificate

```cpp
virtual bool useCertificate(
    SSL_CTX * context,
    X509 * certificate
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::useCertificate](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-usecertificate)


### function usePrivateKey

```cpp
virtual bool usePrivateKey(
    SSL_CTX * context,
    EVP_PKEY * privateKey
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::usePrivateKey](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-useprivatekey)


### function createInstance

```cpp
virtual SSL * createInstance(
    SSL_CTX * context
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::createInstance](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-createinstance)


### function checkPrivateKey

```cpp
virtual bool checkPrivateKey(
    SSL * ssl
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::checkPrivateKey](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-checkprivatekey)


### function createBIOs

```cpp
virtual BIOs createBIOs() override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::createBIOs](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-createbios)


### function setBIOs

```cpp
virtual void setBIOs(
    SSL * ssl,
    const BIOs & bIOs,
    size_t maxBufferSize
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::setBIOs](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-setbios)


### function setConnectState

```cpp
virtual void setConnectState(
    SSL * ssl
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::setConnectState](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-setconnectstate)


### function doHandshake

```cpp
virtual int doHandshake(
    SSL * ssl
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::doHandshake](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-dohandshake)


### function getError

```cpp
virtual int getError(
    SSL * ssl,
    int returnCode
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::getError](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-geterror)


### function free

```cpp
virtual void free(
    SSL * ssl
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::free](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-free)


### function free

```cpp
virtual void free(
    SSL_CTX * context
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::free](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-free)


### function free

```cpp
virtual void free(
    BIO * bio
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::free](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-free)


### function free

```cpp
virtual void free(
    X509 * certificate
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::free](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-free)


### function free

```cpp
virtual void free(
    EVP_PKEY * privateKey
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::free](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-free)


### function bioCtrlPending

```cpp
virtual size_t bioCtrlPending(
    BIO * b
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::bioCtrlPending](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-bioctrlpending)


### function bioRead

```cpp
virtual int bioRead(
    BIO * b,
    void * data,
    int len
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::bioRead](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-bioread)


### function bioWrite

```cpp
virtual int bioWrite(
    BIO * b,
    const void * data,
    int len
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::bioWrite](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-biowrite)


### function getAvailableBytes

```cpp
virtual int getAvailableBytes(
    const SSL * ssl
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::getAvailableBytes](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-getavailablebytes)


### function sslRead

```cpp
virtual int sslRead(
    SSL * ssl,
    void * buf,
    int num
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::sslRead](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-sslread)


### function sslWrite

```cpp
virtual int sslWrite(
    SSL * ssl,
    const void * buf,
    int num
) override
```


**Reimplements**: [aasdk::transport::ISSLWrapper::sslWrite](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-sslwrite)


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000