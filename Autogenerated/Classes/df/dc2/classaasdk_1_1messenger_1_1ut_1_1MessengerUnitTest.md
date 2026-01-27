---
title: aasdk::messenger::ut::MessengerUnitTest

---

# aasdk::messenger::ut::MessengerUnitTest





Inherits from testing::Test

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[MessengerUnitTest](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md#function-messengerunittest)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service | **[ioService_](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md#variable-ioservice-)**  |
| MessageInStreamMock | **[messageInStreamMock_](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md#variable-messageinstreammock-)**  |
| [IMessageInStream::Pointer](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md#typedef-pointer) | **[messageInStream_](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md#variable-messageinstream-)**  |
| MessageOutStreamMock | **[messageOutStreamMock_](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md#variable-messageoutstreammock-)**  |
| [IMessageOutStream::Pointer](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md#typedef-pointer) | **[messageOutStream_](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md#variable-messageoutstream-)**  |
| ReceivePromiseHandlerMock | **[receivePromiseHandlerMock_](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md#variable-receivepromisehandlermock-)**  |
| [ReceivePromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[receivePromise_](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md#variable-receivepromise-)**  |
| SendPromiseHandlerMock | **[sendPromiseHandlerMock_](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md#variable-sendpromisehandlermock-)**  |
| [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) | **[sendPromise_](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md#variable-sendpromise-)**  |

## Protected Functions Documentation

### function MessengerUnitTest

```cpp
inline MessengerUnitTest()
```


## Protected Attributes Documentation

### variable ioService_

```cpp
boost::asio::io_service ioService_;
```


### variable messageInStreamMock_

```cpp
MessageInStreamMock messageInStreamMock_;
```


### variable messageInStream_

```cpp
IMessageInStream::Pointer messageInStream_;
```


### variable messageOutStreamMock_

```cpp
MessageOutStreamMock messageOutStreamMock_;
```


### variable messageOutStream_

```cpp
IMessageOutStream::Pointer messageOutStream_;
```


### variable receivePromiseHandlerMock_

```cpp
ReceivePromiseHandlerMock receivePromiseHandlerMock_;
```


### variable receivePromise_

```cpp
ReceivePromise::Pointer receivePromise_;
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

Updated on 2026-01-27 at 22:19:48 +0000