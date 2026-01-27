---
title: aasdk::common::LogFormatter
summary: Log formatter interface for customizable output formats. 

---

# aasdk::common::LogFormatter



Log formatter interface for customizable output formats. 


`#include <ModernLogger.hpp>`

Inherited by [aasdk::common::AasdkConsoleFormatter](/Classes/d6/d0a/classaasdk_1_1common_1_1AasdkConsoleFormatter.md), [aasdk::common::FileFormatter](/Classes/df/d76/classaasdk_1_1common_1_1FileFormatter.md), [aasdk::common::JsonFormatter](/Classes/d1/d16/classaasdk_1_1common_1_1JsonFormatter.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual | **[~LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md#function-~logformatter)**() =default |
| virtual std::string | **[format](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md#function-format)**(const [LogEntry](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md) & entry) =0 |

## Public Functions Documentation

### function ~LogFormatter

```cpp
virtual ~LogFormatter() =default
```


### function format

```cpp
virtual std::string format(
    const LogEntry & entry
) =0
```


**Reimplemented by**: [aasdk::common::AasdkConsoleFormatter::format](/Classes/d6/d0a/classaasdk_1_1common_1_1AasdkConsoleFormatter.md#function-format), [aasdk::common::JsonFormatter::format](/Classes/d1/d16/classaasdk_1_1common_1_1JsonFormatter.md#function-format), [aasdk::common::FileFormatter::format](/Classes/df/d76/classaasdk_1_1common_1_1FileFormatter.md#function-format)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000