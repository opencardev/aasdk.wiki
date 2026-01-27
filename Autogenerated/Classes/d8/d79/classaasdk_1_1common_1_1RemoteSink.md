---
title: aasdk::common::RemoteSink
summary: Remote sink for network logging. 

---

# aasdk::common::RemoteSink



Remote sink for network logging. 


`#include <ModernLogger.hpp>`

Inherits from [aasdk::common::LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RemoteSink](/Classes/d8/d79/classaasdk_1_1common_1_1RemoteSink.md#function-remotesink)**(const std::string & endpoint) |
| virtual void | **[write](/Classes/d8/d79/classaasdk_1_1common_1_1RemoteSink.md#function-write)**(const std::string & message) override |
| virtual void | **[flush](/Classes/d8/d79/classaasdk_1_1common_1_1RemoteSink.md#function-flush)**() override |

## Additional inherited members

**Public Functions inherited from [aasdk::common::LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md)**

|                | Name           |
| -------------- | -------------- |
| virtual | **[~LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md#function-~logsink)**() =default |


## Public Functions Documentation

### function RemoteSink

```cpp
RemoteSink(
    const std::string & endpoint
)
```


### function write

```cpp
virtual void write(
    const std::string & message
) override
```


**Reimplements**: [aasdk::common::LogSink::write](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md#function-write)


### function flush

```cpp
virtual void flush() override
```


**Reimplements**: [aasdk::common::LogSink::flush](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md#function-flush)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000