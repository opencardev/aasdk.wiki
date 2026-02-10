---
title: aasdk::messenger::ut::MessageOutStreamUnitTest

---

# aasdk::messenger::ut::MessageOutStreamUnitTest





Inherits from testing::Test

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[MessageOutStreamUnitTest](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md#function-messageoutstreamunittest)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service | **[ioService_](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md#variable-ioservice-)**  |
| transport::ut::TransportMock | **[transportMock_](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md#variable-transportmock-)**  |
| [transport::ITransport::Pointer](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#using-pointer) | **[transport_](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md#variable-transport-)**  |
| CryptorMock | **[cryptorMock_](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md#variable-cryptormock-)**  |
| [ICryptor::Pointer](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#typedef-pointer) | **[cryptor_](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md#variable-cryptor-)**  |
| SendPromiseHandlerMock | **[sendPromiseHandlerMock_](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md#variable-sendpromisehandlermock-)**  |
| [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[sendPromise_](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md#variable-sendpromise-)**  |

## Protected Functions Documentation

### function MessageOutStreamUnitTest

```cpp
inline MessageOutStreamUnitTest()
```


## Protected Attributes Documentation

### variable ioService_

```cpp
boost::asio::io_service ioService_;
```


### variable transportMock_

```cpp
transport::ut::TransportMock transportMock_;
```


### variable transport_

```cpp
transport::ITransport::Pointer transport_;
```


### variable cryptorMock_

```cpp
CryptorMock cryptorMock_;
```


### variable cryptor_

```cpp
ICryptor::Pointer cryptor_;
```


### variable sendPromiseHandlerMock_

```cpp
SendPromiseHandlerMock sendPromiseHandlerMock_;
```


### variable sendPromise_

```cpp
SendPromise::Pointer sendPromise_;
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000