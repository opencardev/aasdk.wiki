---
title: aasdk::channel::bluetooth::BluetoothService

---

# aasdk::channel::bluetooth::BluetoothService






`#include <BluetoothService.hpp>`

Inherits from [aasdk::channel::bluetooth::IBluetoothService](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md), [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md), std::enable_shared_from_this< BluetoothService >, [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BluetoothService](/Classes/d7/d4e/classaasdk_1_1channel_1_1bluetooth_1_1BluetoothService.md#function-bluetoothservice)**(boost::asio::io_service::strand & strand, [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) messenger) |
| virtual void | **[receive](/Classes/d7/d4e/classaasdk_1_1channel_1_1bluetooth_1_1BluetoothService.md#function-receive)**([IBluetoothServiceEventHandler::Pointer](/Classes/d2/dd1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothServiceEventHandler.md#typedef-pointer) eventHandler) override |
| void | **[sendChannelOpenResponse](/Classes/d7/d4e/classaasdk_1_1channel_1_1bluetooth_1_1BluetoothService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendBluetoothPairingResponse](/Classes/d7/d4e/classaasdk_1_1channel_1_1bluetooth_1_1BluetoothService.md#function-sendbluetoothpairingresponse)**(const aap_protobuf::service::bluetooth::message::BluetoothPairingResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendBluetoothAuthenticationData](/Classes/d7/d4e/classaasdk_1_1channel_1_1bluetooth_1_1BluetoothService.md#function-sendbluetoothauthenticationdata)**(const aap_protobuf::service::bluetooth::message::BluetoothAuthenticationData & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

## Additional inherited members

**Public Types inherited from [aasdk::channel::bluetooth::IBluetoothService](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IBluetoothService](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md) > | **[Pointer](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md#typedef-pointer)**  |

**Public Functions inherited from [aasdk::channel::bluetooth::IBluetoothService](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IBluetoothService](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md#function-ibluetoothservice)**() =default |
| virtual | **[~IBluetoothService](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md#function-~ibluetoothservice)**() =default |

**Public Functions inherited from [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md)**

|                | Name           |
| -------------- | -------------- |
| | **[Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-channel)**(boost::asio::io_service::strand & strand, [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) messenger, [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId) |
| virtual | **[~Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-~channel)**() =default |
| virtual [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[getId](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-getid)**() const override<br>Get the unique channel identifier (0-7).  |
| void | **[send](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-send)**([messenger::Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

**Protected Attributes inherited from [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md)**

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service::strand & | **[strand_](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#variable-strand-)**  |
| [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) | **[messenger_](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#variable-messenger-)**  |
| [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[channelId_](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#variable-channelid-)**  |

**Public Functions inherited from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-ichannel)**() =default |
| virtual | **[~IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-~ichannel)**() =default |
| virtual [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[getId](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-getid)**() const =0<br>Get the unique channel identifier (0-7).  |
| virtual void | **[send](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-send)**([messenger::Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0<br>Asynchronously send a message on this channel.  |


## Public Functions Documentation

### function BluetoothService

```cpp
BluetoothService(
    boost::asio::io_service::strand & strand,
    messenger::IMessenger::Pointer messenger
)
```


### function receive

```cpp
virtual void receive(
    IBluetoothServiceEventHandler::Pointer eventHandler
) override
```


**Reimplements**: [aasdk::channel::bluetooth::IBluetoothService::receive](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md#function-receive)


### function sendChannelOpenResponse

```cpp
void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) override
```


### function sendBluetoothPairingResponse

```cpp
void sendBluetoothPairingResponse(
    const aap_protobuf::service::bluetooth::message::BluetoothPairingResponse & response,
    SendPromise::Pointer promise
) override
```


### function sendBluetoothAuthenticationData

```cpp
void sendBluetoothAuthenticationData(
    const aap_protobuf::service::bluetooth::message::BluetoothAuthenticationData & response,
    SendPromise::Pointer promise
) override
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000