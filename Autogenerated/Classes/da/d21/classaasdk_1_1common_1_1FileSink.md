---
title: aasdk::common::FileSink
summary: File sink with rotation support. 

---

# aasdk::common::FileSink



File sink with rotation support. 


`#include <ModernLogger.hpp>`

Inherits from [aasdk::common::LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FileSink](/Classes/da/d21/classaasdk_1_1common_1_1FileSink.md#function-filesink)**(const std::string & filename, size_t maxSize =10 *1024 *1024, size_t maxFiles =5) |
| | **[~FileSink](/Classes/da/d21/classaasdk_1_1common_1_1FileSink.md#function-~filesink)**() |
| virtual void | **[write](/Classes/da/d21/classaasdk_1_1common_1_1FileSink.md#function-write)**(const std::string & message) override |
| virtual void | **[flush](/Classes/da/d21/classaasdk_1_1common_1_1FileSink.md#function-flush)**() override |

## Additional inherited members

**Public Functions inherited from [aasdk::common::LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md)**

|                | Name           |
| -------------- | -------------- |
| virtual | **[~LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md#function-~logsink)**() =default |


## Public Functions Documentation

### function FileSink

```cpp
FileSink(
    const std::string & filename,
    size_t maxSize =10 *1024 *1024,
    size_t maxFiles =5
)
```


### function ~FileSink

```cpp
~FileSink()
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

Updated on 2026-02-10 at 19:22:35 +0000