---
title: aasdk::messenger::ut::MessageInStreamUnitTest

---

# aasdk::messenger::ut::MessageInStreamUnitTest





Inherits from testing::Test

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md#function-messageinstreamunittest)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service | **[ioService_](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md#variable-ioservice-)**  |
| transport::ut::TransportMock | **[transportMock_](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md#variable-transportmock-)**  |
| [transport::ITransport::Pointer](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md#using-pointer) | **[transport_](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md#variable-transport-)**  |
| CryptorMock | **[cryptorMock_](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md#variable-cryptormock-)**  |
| [ICryptor::Pointer](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md#typedef-pointer) | **[cryptor_](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md#variable-cryptor-)**  |
| ReceivePromiseHandlerMock | **[receivePromiseHandlerMock_](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md#variable-receivepromisehandlermock-)**  |
| [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[receivePromise_](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md#variable-receivepromise-)**  |

## Protected Functions Documentation

### function MessageInStreamUnitTest

```cpp
inline MessageInStreamUnitTest()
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


### variable receivePromiseHandlerMock_

```cpp
ReceivePromiseHandlerMock receivePromiseHandlerMock_;
```


### variable receivePromise_

```cpp
ReceivePromise::Pointer receivePromise_;
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000