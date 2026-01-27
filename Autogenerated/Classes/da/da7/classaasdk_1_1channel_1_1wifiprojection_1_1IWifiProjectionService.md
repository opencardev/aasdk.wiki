---
title: aasdk::channel::wifiprojection::IWifiProjectionService

---

# aasdk::channel::wifiprojection::IWifiProjectionService






`#include <IWifiProjectionService.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::wifiprojection::WifiProjectionService](/Classes/db/d10/classaasdk_1_1channel_1_1wifiprojection_1_1WifiProjectionService.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IWifiProjectionService](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md) > | **[Pointer](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IWifiProjectionService](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md#function-iwifiprojectionservice)**() =default |
| virtual | **[~IWifiProjectionService](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md#function-~iwifiprojectionservice)**() =default |
| virtual void | **[receive](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md#function-receive)**([IWifiProjectionServiceEventHandler::Pointer](/Classes/d0/df0/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionServiceEventHandler.md#typedef-pointer) eventHandler) =0 |
| virtual void | **[sendChannelOpenResponse](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md#function-sendchannelopenresponse)**(const aap_protobuf::service::control::message::ChannelOpenResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |
| virtual void | **[sendWifiCredentialsResponse](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md#function-sendwificredentialsresponse)**(const aap_protobuf::service::wifiprojection::message::WifiCredentialsResponse & response, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0 |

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
typedef std::shared_ptr<IWifiProjectionService> aasdk::channel::wifiprojection::IWifiProjectionService::Pointer;
```


## Public Functions Documentation

### function IWifiProjectionService

```cpp
IWifiProjectionService() =default
```


### function ~IWifiProjectionService

```cpp
virtual ~IWifiProjectionService() =default
```


### function receive

```cpp
virtual void receive(
    IWifiProjectionServiceEventHandler::Pointer eventHandler
) =0
```


**Reimplemented by**: [aasdk::channel::wifiprojection::WifiProjectionService::receive](/Classes/db/d10/classaasdk_1_1channel_1_1wifiprojection_1_1WifiProjectionService.md#function-receive)


### function sendChannelOpenResponse

```cpp
virtual void sendChannelOpenResponse(
    const aap_protobuf::service::control::message::ChannelOpenResponse & response,
    SendPromise::Pointer promise
) =0
```


### function sendWifiCredentialsResponse

```cpp
virtual void sendWifiCredentialsResponse(
    const aap_protobuf::service::wifiprojection::message::WifiCredentialsResponse & response,
    SendPromise::Pointer promise
) =0
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000