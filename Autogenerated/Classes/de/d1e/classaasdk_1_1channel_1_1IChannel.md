---
title: aasdk::channel::IChannel
summary: Abstract interface for a logical protocol channel in Android Auto. 

---

# aasdk::channel::IChannel



Abstract interface for a logical protocol channel in Android Auto.  [More...](#detailed-description)


`#include <IChannel.hpp>`

Inherited by [aasdk::channel::Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md), [aasdk::channel::bluetooth::IBluetoothService](/Classes/dc/de1/classaasdk_1_1channel_1_1bluetooth_1_1IBluetoothService.md), [aasdk::channel::control::IControlServiceChannel](/Classes/d6/d4c/classaasdk_1_1channel_1_1control_1_1IControlServiceChannel.md), [aasdk::channel::genericnotification::IGenericNotificationService](/Classes/d1/dda/classaasdk_1_1channel_1_1genericnotification_1_1IGenericNotificationService.md), [aasdk::channel::inputsource::IInputSourceService](/Classes/de/d83/classaasdk_1_1channel_1_1inputsource_1_1IInputSourceService.md), [aasdk::channel::mediabrowser::IMediaBrowserService](/Classes/d7/de2/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserService.md), [aasdk::channel::mediaplaybackstatus::IMediaPlaybackStatusService](/Classes/d9/d3d/classaasdk_1_1channel_1_1mediaplaybackstatus_1_1IMediaPlaybackStatusService.md), [aasdk::channel::mediasink::audio::IAudioMediaSinkService](/Classes/dd/d6d/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1IAudioMediaSinkService.md), [aasdk::channel::mediasink::video::IVideoMediaSinkService](/Classes/db/de1/classaasdk_1_1channel_1_1mediasink_1_1video_1_1IVideoMediaSinkService.md), [aasdk::channel::mediasource::IMediaSourceService](/Classes/d3/dce/classaasdk_1_1channel_1_1mediasource_1_1IMediaSourceService.md), [aasdk::channel::navigationstatus::INavigationStatusService](/Classes/d4/d51/classaasdk_1_1channel_1_1navigationstatus_1_1INavigationStatusService.md), [aasdk::channel::phonestatus::IPhoneStatusService](/Classes/d0/d43/classaasdk_1_1channel_1_1phonestatus_1_1IPhoneStatusService.md), [aasdk::channel::radio::IRadioService](/Classes/de/d98/classaasdk_1_1channel_1_1radio_1_1IRadioService.md), [aasdk::channel::sensorsource::ISensorSourceService](/Classes/dd/d07/classaasdk_1_1channel_1_1sensorsource_1_1ISensorSourceService.md), [aasdk::channel::vendorextension::IVendorExtensionService](/Classes/db/d06/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionService.md), [aasdk::channel::wifiprojection::IWifiProjectionService](/Classes/da/da7/classaasdk_1_1channel_1_1wifiprojection_1_1IWifiProjectionService.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-ichannel)**() =default |
| virtual | **[~IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-~ichannel)**() =default |
| virtual [messenger::ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) | **[getId](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-getid)**() const =0<br>Get the unique channel identifier (0-7).  |
| virtual void | **[send](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-send)**([messenger::Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) message, [SendPromise::Pointer](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md#using-pointer) promise) =0<br>Asynchronously send a message on this channel.  |

## Detailed Description

```cpp
class aasdk::channel::IChannel;
```

Abstract interface for a logical protocol channel in Android Auto. 

[IChannel](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md) represents one of the 8 multiplexed channels in the Android Auto protocol. Each channel carries domain-specific traffic (e.g., Control, Media, Navigation). Channels are managed by the Messenger and provide a simple [send()](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-send) interface.

Channels are identified by ChannelId (0-7):

* [Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md) 0: Control (handshake, error recovery)
* [Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md) 1: Bluetooth (calls, pairing)
* [Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md) 2: Media (music playback, song info)
* [Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md) 3: Navigation (turn-by-turn directions)
* Channels 4-7: Additional services (messages, climate, etc.)

Each channel carries framed messages; the Messenger multiplexes them over the physical transport (USB or TCP).

Lifecycle:

* [Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md) created and registered with Messenger
* send(message, promise) called to enqueue message for transmission
* Messenger routes message to physical transport
* On receipt of incoming message for this channel, application is notified
* [Channel](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md) persists until messenger stops or connection drops

Thread Safety: [send()](/Classes/de/d1e/classaasdk_1_1channel_1_1IChannel.md#function-send) is async and callback-based. Implementation must be thread-safe for concurrent sends on different channels. 

## Public Functions Documentation

### function IChannel

```cpp
IChannel() =default
```


### function ~IChannel

```cpp
virtual ~IChannel() =default
```


### function getId

```cpp
virtual messenger::ChannelId getId() const =0
```

Get the unique channel identifier (0-7). 

**Return**: ChannelId for this channel (fixed at registration) 

**Reimplemented by**: [aasdk::channel::Channel::getId](/Classes/d0/d04/classaasdk_1_1channel_1_1Channel.md#function-getid)


### function send

```cpp
virtual void send(
    messenger::Message::Pointer message,
    SendPromise::Pointer promise
) =0
```

Asynchronously send a message on this channel. 

**Parameters**: 

  * **message** Complete protocol message with payload (channel ID must match) 
  * **promise** Promise to resolve when send completes


Enqueues a message for transmission on this channel. Returns immediately; promise resolves when sent or error occurs. The Messenger maintains the per-channel send queue and schedules FIFO transmission.


Promise lifecycle:

* resolve(): Message successfully queued and scheduled for transmission
* reject(error::Error): Send failed (queue overflow, transport error) 


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000