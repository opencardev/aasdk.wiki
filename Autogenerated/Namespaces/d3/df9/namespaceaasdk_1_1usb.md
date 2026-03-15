---
title: aasdk::usb

---

# aasdk::usb



## Namespaces

| Name           |
| -------------- |
| **[aasdk::usb::ut](/Namespaces/dd/d95/namespaceaasdk_1_1usb_1_1ut.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[aasdk::usb::AccessoryModeProtocolVersionQuery](/Classes/d3/d07/classaasdk_1_1usb_1_1AccessoryModeProtocolVersionQuery.md)**  |
| class | **[aasdk::usb::AccessoryModeQuery](/Classes/d3/d95/classaasdk_1_1usb_1_1AccessoryModeQuery.md)**  |
| class | **[aasdk::usb::AccessoryModeQueryChain](/Classes/d2/d0a/classaasdk_1_1usb_1_1AccessoryModeQueryChain.md)**  |
| class | **[aasdk::usb::AccessoryModeQueryChainFactory](/Classes/d9/dfe/classaasdk_1_1usb_1_1AccessoryModeQueryChainFactory.md)**  |
| class | **[aasdk::usb::AccessoryModeQueryFactory](/Classes/d4/d7e/classaasdk_1_1usb_1_1AccessoryModeQueryFactory.md)**  |
| class | **[aasdk::usb::AccessoryModeSendStringQuery](/Classes/d7/d19/classaasdk_1_1usb_1_1AccessoryModeSendStringQuery.md)**  |
| class | **[aasdk::usb::AccessoryModeStartQuery](/Classes/dd/dcd/classaasdk_1_1usb_1_1AccessoryModeStartQuery.md)**  |
| class | **[aasdk::usb::AOAPDevice](/Classes/d1/df8/classaasdk_1_1usb_1_1AOAPDevice.md)**  |
| class | **[aasdk::usb::ConnectedAccessoriesEnumerator](/Classes/d8/de5/classaasdk_1_1usb_1_1ConnectedAccessoriesEnumerator.md)**  |
| class | **[aasdk::usb::IAccessoryModeQuery](/Classes/d4/d67/classaasdk_1_1usb_1_1IAccessoryModeQuery.md)**  |
| class | **[aasdk::usb::IAccessoryModeQueryChain](/Classes/d9/d8d/classaasdk_1_1usb_1_1IAccessoryModeQueryChain.md)**  |
| class | **[aasdk::usb::IAccessoryModeQueryChainFactory](/Classes/df/d50/classaasdk_1_1usb_1_1IAccessoryModeQueryChainFactory.md)**  |
| class | **[aasdk::usb::IAccessoryModeQueryFactory](/Classes/d2/d16/classaasdk_1_1usb_1_1IAccessoryModeQueryFactory.md)**  |
| class | **[aasdk::usb::IAOAPDevice](/Classes/da/dae/classaasdk_1_1usb_1_1IAOAPDevice.md)**  |
| class | **[aasdk::usb::IConnectedAccessoriesEnumerator](/Classes/d9/d47/classaasdk_1_1usb_1_1IConnectedAccessoriesEnumerator.md)**  |
| class | **[aasdk::usb::IUSBEndpoint](/Classes/d8/d81/classaasdk_1_1usb_1_1IUSBEndpoint.md)**  |
| class | **[aasdk::usb::IUSBHub](/Classes/d5/d24/classaasdk_1_1usb_1_1IUSBHub.md)** <br>Abstract interface for USB device discovery and hotplug handling.  |
| class | **[aasdk::usb::IUSBWrapper](/Classes/d2/d62/classaasdk_1_1usb_1_1IUSBWrapper.md)**  |
| class | **[aasdk::usb::USBEndpoint](/Classes/d9/dd8/classaasdk_1_1usb_1_1USBEndpoint.md)**  |
| class | **[aasdk::usb::USBHub](/Classes/dd/d71/classaasdk_1_1usb_1_1USBHub.md)**  |
| class | **[aasdk::usb::USBWrapper](/Classes/d1/de5/classaasdk_1_1usb_1_1USBWrapper.md)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum class| **[AccessoryModeQueryType](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#enum-accessorymodequerytype)** { PROTOCOL_VERSION, SEND_MANUFACTURER, SEND_MODEL, SEND_DESCRIPTION, SEND_VERSION, SEND_URI, SEND_SERIAL, START} |
| enum class| **[AccessoryModeSendStringType](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#enum-accessorymodesendstringtype)** { MANUFACTURER, MODEL, DESCRIPTION, VERSION, URI, SERIAL} |
| using std::shared_ptr< libusb_device_handle > | **[DeviceHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicehandle)**  |
| using std::list< libusb_device * > | **[DeviceList](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicelist)**  |
| using std::shared_ptr< [DeviceList](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicelist) > | **[DeviceListHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-devicelisthandle)**  |
| using std::shared_ptr< libusb_config_descriptor > | **[ConfigDescriptorHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-configdescriptorhandle)**  |
| using std::shared_ptr< libusb_hotplug_callback_handle > | **[HotplugCallbackHandle](/Namespaces/d3/df9/namespaceaasdk_1_1usb.md#using-hotplugcallbackhandle)**  |

## Types Documentation

### enum AccessoryModeQueryType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| PROTOCOL_VERSION | |   |
| SEND_MANUFACTURER | |   |
| SEND_MODEL | |   |
| SEND_DESCRIPTION | |   |
| SEND_VERSION | |   |
| SEND_URI | |   |
| SEND_SERIAL | |   |
| START | |   |




### enum AccessoryModeSendStringType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| MANUFACTURER | |   |
| MODEL | |   |
| DESCRIPTION | |   |
| VERSION | |   |
| URI | |   |
| SERIAL | |   |




### using DeviceHandle

```cpp
using aasdk::usb::DeviceHandle = typedef std::shared_ptr<libusb_device_handle>;
```


### using DeviceList

```cpp
using aasdk::usb::DeviceList = typedef std::list<libusb_device *>;
```


### using DeviceListHandle

```cpp
using aasdk::usb::DeviceListHandle = typedef std::shared_ptr<DeviceList>;
```


### using ConfigDescriptorHandle

```cpp
using aasdk::usb::ConfigDescriptorHandle = typedef std::shared_ptr<libusb_config_descriptor>;
```


### using HotplugCallbackHandle

```cpp
using aasdk::usb::HotplugCallbackHandle = typedef std::shared_ptr<libusb_hotplug_callback_handle>;
```







-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000