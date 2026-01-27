---
title: aasdk::common::LogSink
summary: Log sink interface for customizable output destinations. 

---

# aasdk::common::LogSink



Log sink interface for customizable output destinations. 


`#include <ModernLogger.hpp>`

Inherited by [aasdk::common::ConsoleSink](/Classes/da/d03/classaasdk_1_1common_1_1ConsoleSink.md), [aasdk::common::FileSink](/Classes/da/d21/classaasdk_1_1common_1_1FileSink.md), [aasdk::common::RemoteSink](/Classes/d8/d79/classaasdk_1_1common_1_1RemoteSink.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual | **[~LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md#function-~logsink)**() =default |
| virtual void | **[write](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md#function-write)**(const std::string & formatted_message) =0 |
| virtual void | **[flush](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md#function-flush)**() =0 |

## Public Functions Documentation

### function ~LogSink

```cpp
virtual ~LogSink() =default
```


### function write

```cpp
virtual void write(
    const std::string & formatted_message
) =0
```


**Reimplemented by**: [aasdk::common::ConsoleSink::write](/Classes/da/d03/classaasdk_1_1common_1_1ConsoleSink.md#function-write), [aasdk::common::FileSink::write](/Classes/da/d21/classaasdk_1_1common_1_1FileSink.md#function-write), [aasdk::common::RemoteSink::write](/Classes/d8/d79/classaasdk_1_1common_1_1RemoteSink.md#function-write)


### function flush

```cpp
virtual void flush() =0
```


**Reimplemented by**: [aasdk::common::ConsoleSink::flush](/Classes/da/d03/classaasdk_1_1common_1_1ConsoleSink.md#function-flush), [aasdk::common::FileSink::flush](/Classes/da/d21/classaasdk_1_1common_1_1FileSink.md#function-flush), [aasdk::common::RemoteSink::flush](/Classes/d8/d79/classaasdk_1_1common_1_1RemoteSink.md#function-flush)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000