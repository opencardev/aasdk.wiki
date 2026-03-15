---
title: aasdk::messenger

---

# aasdk::messenger



## Namespaces

| Name           |
| -------------- |
| **[aasdk::messenger::ut](/Namespaces/d6/dd6/namespaceaasdk_1_1messenger_1_1ut.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[aasdk::messenger::ChannelReceiveMessageQueue](/Classes/d1/d04/classaasdk_1_1messenger_1_1ChannelReceiveMessageQueue.md)**  |
| class | **[aasdk::messenger::ChannelReceivePromiseQueue](/Classes/d5/d58/classaasdk_1_1messenger_1_1ChannelReceivePromiseQueue.md)**  |
| class | **[aasdk::messenger::Cryptor](/Classes/d8/d58/classaasdk_1_1messenger_1_1Cryptor.md)**  |
| class | **[aasdk::messenger::FrameHeader](/Classes/d9/d2c/classaasdk_1_1messenger_1_1FrameHeader.md)**  |
| class | **[aasdk::messenger::FrameSize](/Classes/d2/d1e/classaasdk_1_1messenger_1_1FrameSize.md)**  |
| class | **[aasdk::messenger::ICryptor](/Classes/de/d00/classaasdk_1_1messenger_1_1ICryptor.md)**  |
| class | **[aasdk::messenger::IMessageInStream](/Classes/d2/da8/classaasdk_1_1messenger_1_1IMessageInStream.md)**  |
| class | **[aasdk::messenger::IMessageOutStream](/Classes/d3/d87/classaasdk_1_1messenger_1_1IMessageOutStream.md)**  |
| class | **[aasdk::messenger::IMessenger](/Classes/df/d91/classaasdk_1_1messenger_1_1IMessenger.md)**  |
| class | **[aasdk::messenger::Message](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md)**  |
| class | **[aasdk::messenger::MessageId](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md)**  |
| class | **[aasdk::messenger::MessageInStream](/Classes/d0/d61/classaasdk_1_1messenger_1_1MessageInStream.md)**  |
| class | **[aasdk::messenger::MessageOutStream](/Classes/d4/d97/classaasdk_1_1messenger_1_1MessageOutStream.md)**  |
| class | **[aasdk::messenger::Messenger](/Classes/da/d39/classaasdk_1_1messenger_1_1Messenger.md)** <br>Multiplexes bidirectional Android Auto protocol messages across logical channels.  |
| class | **[aasdk::messenger::Timestamp](/Classes/dd/dc8/classaasdk_1_1messenger_1_1Timestamp.md)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum class| **[ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid)** { CONTROL, SENSOR, MEDIA_SINK, MEDIA_SINK_VIDEO, MEDIA_SINK_MEDIA_AUDIO, MEDIA_SINK_GUIDANCE_AUDIO, MEDIA_SINK_SYSTEM_AUDIO, MEDIA_SINK_TELEPHONY_AUDIO, INPUT_SOURCE, MEDIA_SOURCE_MICROPHONE, BLUETOOTH, RADIO, NAVIGATION_STATUS, MEDIA_PLAYBACK_STATUS, PHONE_STATUS, MEDIA_BROWSER, VENDOR_EXTENSION, GENERIC_NOTIFICATION, WIFI_PROJECTION, NONE = 255} |
| enum class| **[EncryptionType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-encryptiontype)** { PLAIN, ENCRYPTED = 1 << 3} |
| enum class| **[FrameSizeType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-framesizetype)** { SHORT, EXTENDED} |
| enum class| **[FrameType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-frametype)** { MIDDLE = 0, FIRST = 1 << 0, LAST = 1 << 1, BULK = FIRST | LAST} |
| enum class| **[MessageType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-messagetype)** { SPECIFIC = 0, CONTROL = 1 << 2} |
| enum class| **[ServiceId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-serviceid)** { CONTROL, SENSOR, MEDIA_SINK, INPUT_SOURCE, MEDIA_SOURCE, BLUETOOTH, RADIO, NAVIGATION_STATUS, MEDIA_PLAYBACK_STATUS, PHONE_STATUS, MEDIA_BROWSER, VENDOR_EXTENSION, GENERIC_NOTIFICATION, WIFI_PROJECTION, NONE = 255} |
| typedef [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< [Message::Pointer](/Classes/dd/d44/classaasdk_1_1messenger_1_1Message.md#using-pointer) > | **[ReceivePromise](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#typedef-receivepromise)**  |
| typedef [io::Promise](/Classes/d9/d4b/classaasdk_1_1io_1_1Promise.md)< void > | **[SendPromise](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#typedef-sendpromise)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| std::string | **[channelIdToString](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#function-channelidtostring)**([ChannelId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-channelid) channelId) |
| std::string | **[frameTypeToString](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#function-frametypetostring)**([FrameType](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-frametype) frameType) |
| std::ostream & | **[operator<<](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#function-operator<<)**(std::ostream & stream, const [aasdk::messenger::MessageId](/Classes/dd/d89/classaasdk_1_1messenger_1_1MessageId.md) & messageId) |
| std::string | **[serviceIdToString](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#function-serviceidtostring)**([ServiceId](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#enum-serviceid) serviceId) |
| std::string | **[readFileContents](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#function-readfilecontents)**(const std::string & filepath) |
| std::string | **[loadCertificate](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#function-loadcertificate)**() |
| std::string | **[loadPrivateKey](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#function-loadprivatekey)**() |

## Attributes

|                | Name           |
| -------------- | -------------- |
| const std::string | **[cCertificate](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#variable-ccertificate)**  |
| const std::string | **[cPrivateKey](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md#variable-cprivatekey)**  |

## Types Documentation

### enum ChannelId

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| CONTROL | |   |
| SENSOR | |   |
| MEDIA_SINK | |   |
| MEDIA_SINK_VIDEO | |   |
| MEDIA_SINK_MEDIA_AUDIO | |   |
| MEDIA_SINK_GUIDANCE_AUDIO | |   |
| MEDIA_SINK_SYSTEM_AUDIO | |   |
| MEDIA_SINK_TELEPHONY_AUDIO | |   |
| INPUT_SOURCE | |   |
| MEDIA_SOURCE_MICROPHONE | |   |
| BLUETOOTH | |   |
| RADIO | |   |
| NAVIGATION_STATUS | |   |
| MEDIA_PLAYBACK_STATUS | |   |
| PHONE_STATUS | |   |
| MEDIA_BROWSER | |   |
| VENDOR_EXTENSION | |   |
| GENERIC_NOTIFICATION | |   |
| WIFI_PROJECTION | |   |
| NONE | 255|   |




### enum EncryptionType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| PLAIN | |   |
| ENCRYPTED | 1 << 3|   |




### enum FrameSizeType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| SHORT | |   |
| EXTENDED | |   |




### enum FrameType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| MIDDLE | 0|   |
| FIRST | 1 << 0|   |
| LAST | 1 << 1|   |
| BULK | FIRST \| LAST|   |




### enum MessageType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| SPECIFIC | 0|   |
| CONTROL | 1 << 2|   |




### enum ServiceId

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| CONTROL | |   |
| SENSOR | |   |
| MEDIA_SINK | |   |
| INPUT_SOURCE | |   |
| MEDIA_SOURCE | |   |
| BLUETOOTH | |   |
| RADIO | |   |
| NAVIGATION_STATUS | |   |
| MEDIA_PLAYBACK_STATUS | |   |
| PHONE_STATUS | |   |
| MEDIA_BROWSER | |   |
| VENDOR_EXTENSION | |   |
| GENERIC_NOTIFICATION | |   |
| WIFI_PROJECTION | |   |
| NONE | 255|   |




### typedef ReceivePromise

```cpp
typedef io::Promise<Message::Pointer> aasdk::messenger::ReceivePromise;
```


### typedef SendPromise

```cpp
typedef io::Promise<void> aasdk::messenger::SendPromise;
```



## Functions Documentation

### function channelIdToString

```cpp
std::string channelIdToString(
    ChannelId channelId
)
```


### function frameTypeToString

```cpp
std::string frameTypeToString(
    FrameType frameType
)
```


### function operator<<

```cpp
std::ostream & operator<<(
    std::ostream & stream,
    const aasdk::messenger::MessageId & messageId
)
```


### function serviceIdToString

```cpp
std::string serviceIdToString(
    ServiceId serviceId
)
```


### function readFileContents

```cpp
static std::string readFileContents(
    const std::string & filepath
)
```


### function loadCertificate

```cpp
static std::string loadCertificate()
```


### function loadPrivateKey

```cpp
static std::string loadPrivateKey()
```



## Attributes Documentation

### variable cCertificate

```cpp
static const std::string cCertificate = "-----BEGIN CERTIFICATE-----\n\
MIIDKjCCAhICARswDQYJKoZIhvcNAQELBQAwWzELMAkGA1UEBhMCVVMxEzARBgNV\n\
BAgMCkNhbGlmb3JuaWExFjAUBgNVBAcMDU1vdW50YWluIFZpZXcxHzAdBgNVBAoM\n\
Fkdvb2dsZSBBdXRvbW90aXZlIExpbmswJhcRMTQwNzA0MDAwMDAwLTA3MDAXETQ1\n\
MDQyOTE0MjgzOC0wNzAwMFMxCzAJBgNVBAYTAkpQMQ4wDAYDVQQIDAVUb2t5bzER\n\
MA8GA1UEBwwISGFjaGlvamkxFDASBgNVBAoMC0pWQyBLZW53b29kMQswCQYDVQQL\n\
DAIwMTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAM911mNnUfx+WJtx\n\
uk06GO7kXRW/gXUVNQBkbAFZmVdVNvLoEQNthi2X8WCOwX6n6oMPxU2MGJnvicP3\n\
6kBqfHhfQ2Fvqlf7YjjhgBHh0lqKShVPxIvdatBjVQ76aym5H3GpkigLGkmeyiVo\n\
VO8oc3cJ1bO96wFRmk7kJbYcEjQyakODPDu4QgWUTwp1Z8Dn41ARMG5OFh6otITL\n\
XBzj9REkUPkxfS03dBXGr5/LIqvSsnxib1hJ47xnYJXROUsBy3e6T+fYZEEzZa7y\n\
7tFioHIQ8G/TziPmvFzmQpaWMGiYfoIgX8WoR3GD1diYW+wBaZTW+4SFUZJmRKgq\n\
TbMNFkMCAwEAATANBgkqhkiG9w0BAQsFAAOCAQEAsGdH5VFn78WsBElMXaMziqFC\n\
zmilkvr85/QpGCIztI0FdF6xyMBJk/gYs2thwvF+tCCpXoO8mjgJuvJZlwr6fHzK\n\
Ox5hNUb06AeMtsUzUfFjSZXKrSR+XmclVd+Z6/ie33VhGePOPTKYmJ/PPfTT9wvT\n\
93qswcxhA+oX5yqLbU3uDPF1ZnJaEeD/YN45K/4eEA4/0SDXaWW14OScdS2LV0Bc\n\
YmsbkPVNYZn37FlY7e2Z4FUphh0A7yME2Eh/e57QxWrJ1wubdzGnX8mrABc67ADU\n\
U5r9tlTRqMs7FGOk6QS2Cxp4pqeVQsrPts4OEwyPUyb3LfFNo3+sP111D9zEow==\n\
-----END CERTIFICATE-----\n";
```


### variable cPrivateKey

```cpp
static const std::string cPrivateKey = "-----BEGIN RSA PRIVATE KEY-----\n\
MIIEowIBAAKCAQEAz3XWY2dR/H5Ym3G6TToY7uRdFb+BdRU1AGRsAVmZV1U28ugR\n\
A22GLZfxYI7Bfqfqgw/FTYwYme+Jw/fqQGp8eF9DYW+qV/tiOOGAEeHSWopKFU/E\n\
i91q0GNVDvprKbkfcamSKAsaSZ7KJWhU7yhzdwnVs73rAVGaTuQlthwSNDJqQ4M8\n\
O7hCBZRPCnVnwOfjUBEwbk4WHqi0hMtcHOP1ESRQ+TF9LTd0Fcavn8siq9KyfGJv\n\
WEnjvGdgldE5SwHLd7pP59hkQTNlrvLu0WKgchDwb9POI+a8XOZClpYwaJh+giBf\n\
xahHcYPV2Jhb7AFplNb7hIVRkmZEqCpNsw0WQwIDAQABAoIBAB2u7ZLheKCY71Km\n\
bhKYqnKb6BmxgfNfqmq4858p07/kKG2O+Mg1xooFgHrhUhwuKGbCPee/kNGNrXeF\n\
pFW9JrwOXVS2pnfaNw6ObUWhuvhLaxgrhqLAdoUEgWoYOHcKzs3zhj8Gf6di+edq\n\
SyTA8+xnUtVZ6iMRKvP4vtCUqaIgBnXdmQbGINP+/4Qhb5R7XzMt/xPe6uMyAIyC\n\
y5Fm9HnvekaepaeFEf3bh4NV1iN/R8px6cFc6ELYxIZc/4Xbm91WGqSdB0iSriaZ\n\
TjgrmaFjSO40tkCaxI9N6DGzJpmpnMn07ifhl2VjnGOYwtyuh6MKEnyLqTrTg9x0\n\
i3mMwskCgYEA9IyljPRerXxHUAJt+cKOayuXyNt80q9PIcGbyRNvn7qIY6tr5ut+\n\
ZbaFgfgHdSJ/4nICRq02HpeDJ8oj9BmhTAhcX6c1irH5ICjRlt40qbPwemIcpybt\n\
mb+DoNYbI8O4dUNGH9IPfGK8dRpOok2m+ftfk94GmykWbZF5CnOKIp8CgYEA2Syc\n\
5xlKB5Qk2ZkwXIzxbzozSfunHhWWdg4lAbyInwa6Y5GB35UNdNWI8TAKZsN2fKvX\n\
RFgCjbPreUbREJaM3oZ92o5X4nFxgjvAE1tyRqcPVbdKbYZgtcqqJX06sW/g3r/3\n\
RH0XPj2SgJIHew9sMzjGWDViMHXLmntI8rVA7d0CgYBOr36JFwvrqERN0ypNpbMr\n\
epBRGYZVSAEfLGuSzEUrUNqXr019tKIr2gmlIwhLQTmCxApFcXArcbbKs7jTzvde\n\
PoZyZJvOr6soFNozP/YT8Ijc5/quMdFbmgqhUqLS5CPS3z2N+YnwDNj0mO1aPcAP\n\
STmcm2DmxdaolJksqrZ0owKBgQCD0KJDWoQmaXKcaHCEHEAGhMrQot/iULQMX7Vy\n\
gl5iN5E2EgFEFZIfUeRWkBQgH49xSFPWdZzHKWdJKwSGDvrdrcABwdfx520/4MhK\n\
d3y7CXczTZbtN1zHuoTfUE0pmYBhcx7AATT0YCblxrynosrHpDQvIefBBh5YW3AB\n\
cKZCOQKBgEM/ixzI/OVSZ0Py2g+XV8+uGQyC5XjQ6cxkVTX3Gs0ZXbemgUOnX8co\n\
eCXS4VrhEf4/HYMWP7GB5MFUOEVtlLiLM05ruUL7CrphdfgayDXVcTPfk75lLhmu\n\
KAwp3tIHPoJOQiKNQ3/qks5km/9dujUGU2ARiU3qmxLMdgegFz8e\n\
-----END RSA PRIVATE KEY-----\n";
```





-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000