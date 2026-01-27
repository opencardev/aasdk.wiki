---
title: aasdk::common

---

# aasdk::common



## Namespaces

| Name           |
| -------------- |
| **[aasdk::common::log_detail](/Namespaces/d0/d00/namespaceaasdk_1_1common_1_1log__detail.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[aasdk::common::AasdkConsoleFormatter](/Classes/d6/d0a/classaasdk_1_1common_1_1AasdkConsoleFormatter.md)** <br>Console formatter for AASDK logs.  |
| class | **[aasdk::common::ConsoleSink](/Classes/da/d03/classaasdk_1_1common_1_1ConsoleSink.md)** <br>Console sink for stdout/stderr output.  |
| struct | **[aasdk::common::DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md)**  |
| struct | **[aasdk::common::DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md)**  |
| class | **[aasdk::common::FileFormatter](/Classes/df/d76/classaasdk_1_1common_1_1FileFormatter.md)** <br>File formatter optimized for log files.  |
| class | **[aasdk::common::FileSink](/Classes/da/d21/classaasdk_1_1common_1_1FileSink.md)** <br>File sink with rotation support.  |
| class | **[aasdk::common::JsonFormatter](/Classes/d1/d16/classaasdk_1_1common_1_1JsonFormatter.md)** <br>JSON formatter for structured logging.  |
| struct | **[aasdk::common::LogEntry](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md)** <br>Log entry structure containing all relevant information.  |
| class | **[aasdk::common::LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md)** <br>Log formatter interface for customizable output formats.  |
| class | **[aasdk::common::LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md)** <br>Log sink interface for customizable output destinations.  |
| class | **[aasdk::common::ModernLogger](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md)** <br>Modern logger for AASDK with comprehensive features.  |
| class | **[aasdk::common::RemoteSink](/Classes/d8/d79/classaasdk_1_1common_1_1RemoteSink.md)** <br>Remote sink for network logging.  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum class| **[LogLevel](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-loglevel)** { TRACE = 0, DEBUG = 1, INFO = 2, WARN = 3, ERROR = 4, FATAL = 5}<br>Modern logging levels with detailed categorization.  |
| enum class| **[LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory)** { SYSTEM, TRANSPORT, CHANNEL, USB, TCP, MESSENGER, PROTOCOL, AUDIO, VIDEO, INPUT, SENSOR, BLUETOOTH, WIFI, GENERAL, CHANNEL_CONTROL, CHANNEL_BLUETOOTH, CHANNEL_MEDIA_SINK, CHANNEL_MEDIA_SOURCE, CHANNEL_INPUT_SOURCE, CHANNEL_SENSOR_SOURCE, CHANNEL_NAVIGATION, CHANNEL_PHONE_STATUS, CHANNEL_RADIO, CHANNEL_NOTIFICATION, CHANNEL_VENDOR_EXT, CHANNEL_WIFI_PROJECTION, CHANNEL_MEDIA_BROWSER, CHANNEL_PLAYBACK_STATUS, AUDIO_GUIDANCE, AUDIO_MEDIA, AUDIO_SYSTEM, AUDIO_TELEPHONY, AUDIO_MICROPHONE, VIDEO_SINK, VIDEO_CHANNEL}<br>Log categories specific to AASDK components.  |
| using std::vector< uint8_t > | **[Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| template <typename DataType \> <br>void | **[copy](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#function-copy)**(DataType & data, const [DataBuffer](/Classes/dc/d47/structaasdk_1_1common_1_1DataBuffer.md) & buffer) |
| template <typename DataType \> <br>void | **[copy](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#function-copy)**(DataType & data, const [DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) |
| [common::Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) | **[createData](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#function-createdata)**(const [DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) |
| std::string | **[dump](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#function-dump)**(const [Data](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#using-data) & data) |
| std::string | **[dump](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#function-dump)**(const [DataConstBuffer](/Classes/d8/d8a/structaasdk_1_1common_1_1DataConstBuffer.md) & buffer) |
| std::string | **[uint8_to_hex_string](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#function-uint8-to-hex-string)**(const uint8_t * v, const size_t s) |

## Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr size_t | **[cStaticDataSize](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#variable-cstaticdatasize)**  |

## Types Documentation

### enum LogLevel

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| TRACE | 0|   |
| DEBUG | 1|   |
| INFO | 2|   |
| WARN | 3|   |
| ERROR | 4|   |
| FATAL | 5|   |



Modern logging levels with detailed categorization. 

### enum LogCategory

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| SYSTEM | |   |
| TRANSPORT | |   |
| CHANNEL | |   |
| USB | |   |
| TCP | |   |
| MESSENGER | |   |
| PROTOCOL | |   |
| AUDIO | |   |
| VIDEO | |   |
| INPUT | |   |
| SENSOR | |   |
| BLUETOOTH | |   |
| WIFI | |   |
| GENERAL | |   |
| CHANNEL_CONTROL | |   |
| CHANNEL_BLUETOOTH | |   |
| CHANNEL_MEDIA_SINK | |   |
| CHANNEL_MEDIA_SOURCE | |   |
| CHANNEL_INPUT_SOURCE | |   |
| CHANNEL_SENSOR_SOURCE | |   |
| CHANNEL_NAVIGATION | |   |
| CHANNEL_PHONE_STATUS | |   |
| CHANNEL_RADIO | |   |
| CHANNEL_NOTIFICATION | |   |
| CHANNEL_VENDOR_EXT | |   |
| CHANNEL_WIFI_PROJECTION | |   |
| CHANNEL_MEDIA_BROWSER | |   |
| CHANNEL_PLAYBACK_STATUS | |   |
| AUDIO_GUIDANCE | |   |
| AUDIO_MEDIA | |   |
| AUDIO_SYSTEM | |   |
| AUDIO_TELEPHONY | |   |
| AUDIO_MICROPHONE | |   |
| VIDEO_SINK | |   |
| VIDEO_CHANNEL | |   |



Log categories specific to AASDK components. 

### using Data

```cpp
using aasdk::common::Data = typedef std::vector<uint8_t>;
```



## Functions Documentation

### function copy

```cpp
template <typename DataType >
void copy(
    DataType & data,
    const DataBuffer & buffer
)
```


### function copy

```cpp
template <typename DataType >
void copy(
    DataType & data,
    const DataConstBuffer & buffer
)
```


### function createData

```cpp
common::Data createData(
    const DataConstBuffer & buffer
)
```


### function dump

```cpp
std::string dump(
    const Data & data
)
```


### function dump

```cpp
std::string dump(
    const DataConstBuffer & buffer
)
```


### function uint8_to_hex_string

```cpp
std::string uint8_to_hex_string(
    const uint8_t * v,
    const size_t s
)
```



## Attributes Documentation

### variable cStaticDataSize

```cpp
static constexpr size_t cStaticDataSize = 30 * 1024 * 1024;
```





-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000