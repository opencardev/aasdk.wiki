---
title: aasdk::common::ConsoleSink
summary: Console sink for stdout/stderr output. 

---

# aasdk::common::ConsoleSink



Console sink for stdout/stderr output. 


`#include <ModernLogger.hpp>`

Inherits from [aasdk::common::LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ConsoleSink](/Classes/da/d03/classaasdk_1_1common_1_1ConsoleSink.md#function-consolesink)**(bool useStderr =false) |
| virtual void | **[write](/Classes/da/d03/classaasdk_1_1common_1_1ConsoleSink.md#function-write)**(const std::string & message) override |
| virtual void | **[flush](/Classes/da/d03/classaasdk_1_1common_1_1ConsoleSink.md#function-flush)**() override |

## Additional inherited members

**Public Functions inherited from [aasdk::common::LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md)**

|                | Name           |
| -------------- | -------------- |
| virtual | **[~LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md#function-~logsink)**() =default |


## Public Functions Documentation

### function ConsoleSink

```cpp
ConsoleSink(
    bool useStderr =false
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

Updated on 2026-03-15 at 09:02:41 +0000