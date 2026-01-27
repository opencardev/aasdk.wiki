---
title: aasdk::transport::ISSLWrapper

---

# aasdk::transport::ISSLWrapper






`#include <ISSLWrapper.hpp>`

Inherited by [aasdk::transport::SSLWrapper](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::pair< BIO *, BIO * > | **[BIOs](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#using-bios)**  |
| using std::shared_ptr< [ISSLWrapper](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md) > | **[Pointer](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#using-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ISSLWrapper](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-isslwrapper)**() =default |
| virtual | **[~ISSLWrapper](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-~isslwrapper)**() =default |
| virtual X509 * | **[readCertificate](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-readcertificate)**(const std::string & certificate) =0 |
| virtual EVP_PKEY * | **[readPrivateKey](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-readprivatekey)**(const std::string & privateKey) =0 |
| virtual const SSL_METHOD * | **[getMethod](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-getmethod)**() =0 |
| virtual SSL_CTX * | **[createContext](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-createcontext)**(const SSL_METHOD * method) =0 |
| virtual bool | **[useCertificate](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-usecertificate)**(SSL_CTX * context, X509 * certificate) =0 |
| virtual bool | **[usePrivateKey](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-useprivatekey)**(SSL_CTX * context, EVP_PKEY * privateKey) =0 |
| virtual SSL * | **[createInstance](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-createinstance)**(SSL_CTX * context) =0 |
| virtual bool | **[checkPrivateKey](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-checkprivatekey)**(SSL * ssl) =0 |
| virtual std::pair< BIO *, BIO * > | **[createBIOs](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-createbios)**() =0 |
| virtual void | **[setBIOs](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-setbios)**(SSL * ssl, const [BIOs](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#using-bios) & bIOs, size_t maxBufferSize) =0 |
| virtual void | **[setConnectState](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-setconnectstate)**(SSL * ssl) =0 |
| virtual int | **[doHandshake](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-dohandshake)**(SSL * ssl) =0 |
| virtual void | **[free](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-free)**(SSL * ssl) =0 |
| virtual void | **[free](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-free)**(SSL_CTX * context) =0 |
| virtual void | **[free](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-free)**(BIO * bio) =0 |
| virtual void | **[free](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-free)**(X509 * certificate) =0 |
| virtual void | **[free](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-free)**(EVP_PKEY * privateKey) =0 |
| virtual size_t | **[bioCtrlPending](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-bioctrlpending)**(BIO * b) =0 |
| virtual int | **[bioRead](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-bioread)**(BIO * b, void * data, int len) =0 |
| virtual int | **[bioWrite](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-biowrite)**(BIO * b, const void * data, int len) =0 |
| virtual int | **[getAvailableBytes](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-getavailablebytes)**(const SSL * ssl) =0 |
| virtual int | **[sslRead](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-sslread)**(SSL * ssl, void * buf, int num) =0 |
| virtual int | **[sslWrite](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-sslwrite)**(SSL * ssl, const void * buf, int num) =0 |
| virtual int | **[getError](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md#function-geterror)**(SSL * ssl, int returnCode) =0 |

## Public Types Documentation

### using BIOs

```cpp
using aasdk::transport::ISSLWrapper::BIOs =  std::pair<BIO *, BIO *>;
```


### using Pointer

```cpp
using aasdk::transport::ISSLWrapper::Pointer =  std::shared_ptr<ISSLWrapper>;
```


## Public Functions Documentation

### function ISSLWrapper

```cpp
ISSLWrapper() =default
```


### function ~ISSLWrapper

```cpp
virtual ~ISSLWrapper() =default
```


### function readCertificate

```cpp
virtual X509 * readCertificate(
    const std::string & certificate
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::readCertificate](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-readcertificate)


### function readPrivateKey

```cpp
virtual EVP_PKEY * readPrivateKey(
    const std::string & privateKey
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::readPrivateKey](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-readprivatekey)


### function getMethod

```cpp
virtual const SSL_METHOD * getMethod() =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::getMethod](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-getmethod)


### function createContext

```cpp
virtual SSL_CTX * createContext(
    const SSL_METHOD * method
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::createContext](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-createcontext)


### function useCertificate

```cpp
virtual bool useCertificate(
    SSL_CTX * context,
    X509 * certificate
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::useCertificate](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-usecertificate)


### function usePrivateKey

```cpp
virtual bool usePrivateKey(
    SSL_CTX * context,
    EVP_PKEY * privateKey
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::usePrivateKey](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-useprivatekey)


### function createInstance

```cpp
virtual SSL * createInstance(
    SSL_CTX * context
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::createInstance](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-createinstance)


### function checkPrivateKey

```cpp
virtual bool checkPrivateKey(
    SSL * ssl
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::checkPrivateKey](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-checkprivatekey)


### function createBIOs

```cpp
virtual std::pair< BIO *, BIO * > createBIOs() =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::createBIOs](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-createbios)


### function setBIOs

```cpp
virtual void setBIOs(
    SSL * ssl,
    const BIOs & bIOs,
    size_t maxBufferSize
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::setBIOs](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-setbios)


### function setConnectState

```cpp
virtual void setConnectState(
    SSL * ssl
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::setConnectState](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-setconnectstate)


### function doHandshake

```cpp
virtual int doHandshake(
    SSL * ssl
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::doHandshake](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-dohandshake)


### function free

```cpp
virtual void free(
    SSL * ssl
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::free](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-free)


### function free

```cpp
virtual void free(
    SSL_CTX * context
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::free](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-free)


### function free

```cpp
virtual void free(
    BIO * bio
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::free](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-free)


### function free

```cpp
virtual void free(
    X509 * certificate
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::free](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-free)


### function free

```cpp
virtual void free(
    EVP_PKEY * privateKey
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::free](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-free)


### function bioCtrlPending

```cpp
virtual size_t bioCtrlPending(
    BIO * b
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::bioCtrlPending](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-bioctrlpending)


### function bioRead

```cpp
virtual int bioRead(
    BIO * b,
    void * data,
    int len
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::bioRead](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-bioread)


### function bioWrite

```cpp
virtual int bioWrite(
    BIO * b,
    const void * data,
    int len
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::bioWrite](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-biowrite)


### function getAvailableBytes

```cpp
virtual int getAvailableBytes(
    const SSL * ssl
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::getAvailableBytes](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-getavailablebytes)


### function sslRead

```cpp
virtual int sslRead(
    SSL * ssl,
    void * buf,
    int num
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::sslRead](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-sslread)


### function sslWrite

```cpp
virtual int sslWrite(
    SSL * ssl,
    const void * buf,
    int num
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::sslWrite](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-sslwrite)


### function getError

```cpp
virtual int getError(
    SSL * ssl,
    int returnCode
) =0
```


**Reimplemented by**: [aasdk::transport::SSLWrapper::getError](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md#function-geterror)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000