---
title: aasdk::channel::Channel

---

# aasdk::channel::Channel






`#include <Channel.hpp>`

Inherits from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)

Inherited by [aasdk::channel::bluetooth::BluetoothService](/Classes/d7/d4e/classaasdk_1_1channel_1_1bluetooth_1_1BluetoothService.md), [aasdk::channel::control::ControlServiceChannel](/Classes/d1/db6/classaasdk_1_1channel_1_1control_1_1ControlServiceChannel.md), [aasdk::channel::genericnotification::GenericNotificationService](/Classes/d7/dbf/classaasdk_1_1channel_1_1genericnotification_1_1GenericNotificationService.md), [aasdk::channel::inputsource::InputSourceService](/Classes/d3/db2/classaasdk_1_1channel_1_1inputsource_1_1InputSourceService.md), [aasdk::channel::mediabrowser::MediaBrowserService](/Classes/dd/deb/classaasdk_1_1channel_1_1mediabrowser_1_1MediaBrowserService.md), [aasdk::channel::mediaplaybackstatus::MediaPlaybackStatusService](/Classes/d4/d0e/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1MediaPlaybackStatusService.md), [aasdk::channel::mediasink::audio::AudioMediaSinkService](/Classes/d0/daa/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1AudioMediaSinkService.md), [aasdk::channel::mediasink::video::VideoMediaSinkService](/Classes/d2/d62/classaasdk_1_1channel_1_1mediasink_1_1video_1_1VideoMediaSinkService.md), [aasdk::channel::mediasource::MediaSourceService](/Classes/d1/d39/classaasdk_1_1channel_1_1mediasource_1_1MediaSourceService.md), [aasdk::channel::navigationstatus::NavigationStatusService](/Classes/d6/d85/classaasdk_1_1channel_1_1navigationstatus_1_1NavigationStatusService.md), [aasdk::channel::phonestatus::PhoneStatusService](/Classes/d0/df5/classaasdk_1_1channel_1_1phonestatus_1_1PhoneStatusService.md), [aasdk::channel::radio::RadioService](/Classes/de/d62/classaasdk_1_1channel_1_1radio_1_1RadioService.md), [aasdk::channel::sensorsource::SensorSourceService](/Classes/de/d22/classaasdk_1_1channel_1_1sensorsource_1_1SensorSourceService.md), [aasdk::channel::vendorextension::VendorExtensionService](/Classes/d9/dee/classaasdk_1_1channel_1_1vendorextension_1_1VendorExtensionService.md), [aasdk::channel::wifiprojection::WifiProjectionService](/Classes/db/d10/classaasdk_1_1channel_1_1wifiprojection_1_1WifiProjectionService.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-channel)**(boost::asio::io_service::strand & strand, [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) messenger, [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId) |
| virtual | **[~Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-~channel)**() =default |
| virtual [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[getId](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-getid)**() const override<br>Get the unique channel identifier (0-7).  |
| void | **[send](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-send)**([messenger::Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) override |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| boost::asio::io_service::strand & | **[strand_](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#variable-strand-)**  |
| [messenger::IMessenger::Pointer](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md#typedef-pointer) | **[messenger_](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#variable-messenger-)**  |
| [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[channelId_](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#variable-channelid-)**  |

## Additional inherited members

**Public Functions inherited from [aasdk::channel::IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md)**

|                | Name           |
| -------------- | -------------- |
| | **[IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-ichannel)**() =default |
| virtual | **[~IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-~ichannel)**() =default |


## Public Functions Documentation

### function Channel

```cpp
Channel(
    boost::asio::io_service::strand & strand,
    messenger::IMessenger::Pointer messenger,
    messenger::ChannelId channelId
)
```


### function ~Channel

```cpp
virtual ~Channel() =default
```


### function getId

```cpp
virtual messenger::ChannelId getId() const override
```

Get the unique channel identifier (0-7). 

**Return**: ChannelId for this channel (fixed at registration) 

**Reimplements**: [aasdk::channel::IChannel::getId](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-getid)


### function send

```cpp
void send(
    messenger::Message::Pointer message,
    SendPromise::Pointer promise
) override
```


## Protected Attributes Documentation

### variable strand_

```cpp
boost::asio::io_service::strand & strand_;
```


### variable messenger_

```cpp
messenger::IMessenger::Pointer messenger_;
```


### variable channelId_

```cpp
messenger::ChannelId channelId_;
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000