---
title: aasdk::channel::wifiprojection::IWifiProjectionServiceEventHandler

---

# aasdk::channel::wifiprojection::IWifiProjectionServiceEventHandler






`#include <IWifiProjectionServiceEventHandler.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::shared_ptr< [IWifiProjectionServiceEventHandler](/Classes/d0/df0/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionServiceEventHandler.md) > | **[Pointer](/Classes/d0/df0/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionServiceEventHandler.md#typedef-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IWifiProjectionServiceEventHandler](/Classes/d0/df0/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionServiceEventHandler.md#function-iwifiprojectionserviceeventhandler)**() =default |
| virtual | **[~IWifiProjectionServiceEventHandler](/Classes/d0/df0/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionServiceEventHandler.md#function-~iwifiprojectionserviceeventhandler)**() =default |
| virtual void | **[onWifiCredentialsRequest](/Classes/d0/df0/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionServiceEventHandler.md#function-onwificredentialsrequest)**(const aap_protobuf::service::wifiprojection::message::WifiCredentialsRequest & request) =0 |
| virtual void | **[onChannelOpenRequest](/Classes/d0/df0/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionServiceEventHandler.md#function-onchannelopenrequest)**(const aap_protobuf::service::control::message::ChannelOpenRequest & request) =0 |
| virtual void | **[onChannelError](/Classes/d0/df0/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionServiceEventHandler.md#function-onchannelerror)**(const [error::Error](/Classes/d6/d4b/classaasdk_1_1error_1_1Error.md) & e) =0 |

## Public Types Documentation

### typedef Pointer

```cpp
typedef std::shared_ptr<IWifiProjectionServiceEventHandler> aasdk::channel::wifiprojection::IWifiProjectionServiceEventHandler::Pointer;
```


## Public Functions Documentation

### function IWifiProjectionServiceEventHandler

```cpp
IWifiProjectionServiceEventHandler() =default
```


### function ~IWifiProjectionServiceEventHandler

```cpp
virtual ~IWifiProjectionServiceEventHandler() =default
```


### function onWifiCredentialsRequest

```cpp
virtual void onWifiCredentialsRequest(
    const aap_protobuf::service::wifiprojection::message::WifiCredentialsRequest & request
) =0
```


### function onChannelOpenRequest

```cpp
virtual void onChannelOpenRequest(
    const aap_protobuf::service::control::message::ChannelOpenRequest & request
) =0
```


### function onChannelError

```cpp
virtual void onChannelError(
    const error::Error & e
) =0
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000