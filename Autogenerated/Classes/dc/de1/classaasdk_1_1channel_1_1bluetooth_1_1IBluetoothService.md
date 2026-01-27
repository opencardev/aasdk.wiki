---
title: aasdk::channel::bluetooth::IBluetoothService

---

# aasdk::channel::bluetooth::IBluetoothService






`#include <IBluetoothService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::bluetooth::BluetoothService](/Classes/d7/d4e/classaasdk_1_1channel_1_1bluetooth_1_1BluetoothService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IBluetoothService](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md) > | **[Pointer](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IBluetoothService](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md#function-ibluetoothservice)**() =default |
| virtual | **[~IBluetoothService](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md#function-~ibluetoothservice)**() =default |
| virtual void | **[receive](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md#function-receive)**([IBluetoothServiceEventHandler::Pointer](/Classes/d2/dd1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendBluetoothAuthenticationData](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md#function-sendbluetoothauthenticationdata)**(const aap_protobuf::service::bluetooth::message::BluetoothAuthenticationData & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendBluetoothPairingResponse](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md#function-sendbluetoothpairingresponse)**(const aap_protobuf::service::bluetooth::message::BluetoothPairingResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

## Additional inherited members

**Public Functions inherited from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-ichannel)**() =default |
| virtual | **[~IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-~ichannel)**() =default |
| virtual [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[getId](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-getid)**() const =0<br>Get the unique channel identifier (0-7).  |
| virtual void | **[send](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-send)**([messenger::Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0<br>Asynchronously send a message on this channel.  |


## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IBluetoothService> aasdk::channel::bluetooth::IBluetoothService::Pointer;
```


## Public Functions Documentation

### function IBluetoothService

```cpp
IBluetoothService() =default
```


### function ~IBluetoothService

```cpp
virtual ~IBluetoothService() =default
```


### function receive

```cpp
virtual void receive(
    IBluetoothServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::bluetooth::BluetoothService::receive](/Classes/d7/d4e/classaasdk_1_1channel_1_1bluetooth_1_1BluetoothService.md#function-receive)


### function sendChannelOpenResponse

```cpp
virtual void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) =0
```


### function sendBluetoothAuthenticationData

```cpp
virtual void sendBluetoothAuthenticationData(
    const aap_protobuf::service::bluetooth::message::BluetoothAuthenticationData & response,
    SendPromise::Pointer promise
) =0
```


### function sendBluetoothPairingResponse

```cpp
virtual void sendBluetoothPairingResponse(
    const aap_protobuf::service::bluetooth::message::BluetoothPairingResponse & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000