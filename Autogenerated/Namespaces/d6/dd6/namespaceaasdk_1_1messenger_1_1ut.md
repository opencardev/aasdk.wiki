---
title: aasdk::messenger::ut

---

# aasdk::messenger::ut



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[aasdk::messenger::ut::MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md)**  |
| class | **[aasdk::messenger::ut::MessageOutStreamUnitTest](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md)**  |
| class | **[aasdk::messenger::ut::MessengerUnitTest](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| | **[ACTION](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-action)**(ThrowSSLReadException ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md) , MessageInStream_ReceivePlainMessage ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md) , MessageInStream_ReceiveEncryptedMessage ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md) , MessageInStream_MessageDecryptionFailed ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md) , MessageInStream_FramePayloadReceiveFailed ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md) , MessageInStream_FramePayloadSizeReceiveFailed ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md) , MessageInStream_FrameHeaderReceiveFailed ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md) , MessageInStream_ReceiveSplittedMessage ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md) , MessageInStream_IntertwinedChannelsContinueReceivingWithoutResolving ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md) , MessageInStream_InactiveCryptorTlsControlPayloadGetsEncapsulatedSslPrefix ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md) , MessageInStream_InactiveCryptorNonTlsControlPayloadPassesThroughRaw ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md) , MessageInStream_InactiveCryptorTlsVideoPayloadDoesNotSynthesizeControlMessageId ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageInStreamUnitTest](/Classes/db/d7f/classaasdk_1_1messenger_1_1ut_1_1MessageInStreamUnitTest.md) , MessageInStream_RejectWhenInProgress ) |
| | **[ACTION](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-action)**(ThrowSSLWriteException ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageOutStreamUnitTest](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md) , MessageOutStream_SendPlainMessage ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageOutStreamUnitTest](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md) , MessageOutStream_SendEncryptedMessage ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageOutStreamUnitTest](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md) , MessageOutStream_MessageEncryptionFailed ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageOutStreamUnitTest](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md) , MessageOutStream_SendError ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessageOutStreamUnitTest](/Classes/de/d76/classaasdk_1_1messenger_1_1ut_1_1MessageOutStreamUnitTest.md) , MessageOutStream_SendSplittedMessage ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessengerUnitTest](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md) , Messenger_Receive ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessengerUnitTest](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md) , Messenger_DirectReceive ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessengerUnitTest](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md) , Messenger_OnlyOneReceiveAtATime ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessengerUnitTest](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md) , Messenger_Send ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessengerUnitTest](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md) , Messenger_OnlyOneSendAtATime ) |
| | **[TEST_F](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md#function-test-f)**([MessengerUnitTest](/Classes/df/dc2/classaasdk_1_1messenger_1_1ut_1_1MessengerUnitTest.md) , Messenger_SendFailed ) |


## Functions Documentation

### function ACTION

```cpp
ACTION(
    ThrowSSLReadException 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageInStreamUnitTest ,
    MessageInStream_ReceivePlainMessage 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageInStreamUnitTest ,
    MessageInStream_ReceiveEncryptedMessage 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageInStreamUnitTest ,
    MessageInStream_MessageDecryptionFailed 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageInStreamUnitTest ,
    MessageInStream_FramePayloadReceiveFailed 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageInStreamUnitTest ,
    MessageInStream_FramePayloadSizeReceiveFailed 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageInStreamUnitTest ,
    MessageInStream_FrameHeaderReceiveFailed 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageInStreamUnitTest ,
    MessageInStream_ReceiveSplittedMessage 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageInStreamUnitTest ,
    MessageInStream_IntertwinedChannelsContinueReceivingWithoutResolving 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageInStreamUnitTest ,
    MessageInStream_InactiveCryptorTlsControlPayloadGetsEncapsulatedSslPrefix 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageInStreamUnitTest ,
    MessageInStream_InactiveCryptorNonTlsControlPayloadPassesThroughRaw 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageInStreamUnitTest ,
    MessageInStream_InactiveCryptorTlsVideoPayloadDoesNotSynthesizeControlMessageId 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageInStreamUnitTest ,
    MessageInStream_RejectWhenInProgress 
)
```


### function ACTION

```cpp
ACTION(
    ThrowSSLWriteException 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageOutStreamUnitTest ,
    MessageOutStream_SendPlainMessage 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageOutStreamUnitTest ,
    MessageOutStream_SendEncryptedMessage 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageOutStreamUnitTest ,
    MessageOutStream_MessageEncryptionFailed 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageOutStreamUnitTest ,
    MessageOutStream_SendError 
)
```


### function TEST_F

```cpp
TEST_F(
    MessageOutStreamUnitTest ,
    MessageOutStream_SendSplittedMessage 
)
```


### function TEST_F

```cpp
TEST_F(
    MessengerUnitTest ,
    Messenger_Receive 
)
```


### function TEST_F

```cpp
TEST_F(
    MessengerUnitTest ,
    Messenger_DirectReceive 
)
```


### function TEST_F

```cpp
TEST_F(
    MessengerUnitTest ,
    Messenger_OnlyOneReceiveAtATime 
)
```


### function TEST_F

```cpp
TEST_F(
    MessengerUnitTest ,
    Messenger_Send 
)
```


### function TEST_F

```cpp
TEST_F(
    MessengerUnitTest ,
    Messenger_OnlyOneSendAtATime 
)
```


### function TEST_F

```cpp
TEST_F(
    MessengerUnitTest ,
    Messenger_SendFailed 
)
```






-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000