---
title: aasdk::channel::wifiprojection::WifiProjectionService

---

# aasdk::channel::wifiprojection::WifiProjectionService






`#include <WifiProjectionService.hpp>`

Inherits from [aasdk::channel::wifiprojection::IWifiProjectionService](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md), [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md), std::enable_shared_from_this< WifiProjectionService >, [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[WifiProjectionService](/Classes/db/d10/classaasdk_1_1channel_1_1wifiprojection_1_1WifiProjectionService.md#function-wifiprojectionservice)**(boost::asio::io_service::strand & strand, [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) messenger) |
| virtual void | **[receive](/Classes/db/d10/classaasdk_1_1channel_1_1wifiprojection_1_1WifiProjectionService.md#function-receive)**([IWifiProjectionServiceEventHandler::Pointer](/Classes/d0/df0/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionServiceEventHandler.md#typedef-pointer) eventHandler) override |
| void | **[sendChannelOpenResponse](/Classes/db/d10/classaasdk_1_1channel_1_1wifiprojection_1_1WifiProjectionService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |
| void | **[sendWifiCredentialsResponse](/Classes/db/d10/classaasdk_1_1channel_1_1wifiprojection_1_1WifiProjectionService.md#function-sendwificredentialsresponse)**(const aap_protobuf::service::wifiprojection::message::WifiCredentialsResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

## Additional inherited members

**Public Types inherited from [aasdk::channel::wifiprojection::IWifiProjectionService](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IWifiProjectionService](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md) > | **[Pointer](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md#typedef-pointer)**  |

**Public Functions inherited from [aasdk::channel::wifiprojection::IWifiProjectionService](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IWifiProjectionService](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md#function-iwifiprojectionservice)**() =default |
| virtual | **[~IWifiProjectionService](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md#function-~iwifiprojectionservice)**() =default |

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

### function WifiProjectionService

```cpp
WifiProjectionService(
    boost::asio::io_service::strand & strand,
    messenger::IMessenger::Pointer messenger
)
```


### function receive

```cpp
virtual void receive(
    IWifiProjectionServiceEventHandler::Pointer eventHandler
) override
```


**Reimplements**: [aasdk::channel::wifiprojection::IWifiProjectionService::receive](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md#function-receive)


### function sendChannelOpenResponse

```cpp
void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) override
```


### function sendWifiCredentialsResponse

```cpp
void sendWifiCredentialsResponse(
    const aap_protobuf::service::wifiprojection::message::WifiCredentialsResponse & response,
    SendPromise::Pointer promise
) override
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000