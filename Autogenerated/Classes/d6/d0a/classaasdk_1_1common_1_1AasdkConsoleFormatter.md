---
title: aasdk::common::AasdkConsoleFormatter
summary: Console formatter for AASDK logs. 

---

# aasdk::common::AasdkConsoleFormatter



Console formatter for AASDK logs. 


`#include <ModernLogger.hpp>`

Inherits from [aasdk::common::LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[AasdkConsoleFormatter](/Classes/d6/d0a/classaasdk_1_1common_1_1AasdkConsoleFormatter.md#function-aasdkconsoleformatter)**(bool useColors =true, bool showThreadId =false, bool showLocation =true) |
| virtual std::string | **[format](/Classes/d6/d0a/classaasdk_1_1common_1_1AasdkConsoleFormatter.md#function-format)**(const [LogEntry](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md) & entry) override |

## Additional inherited members

**Public Functions inherited from [aasdk::common::LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md)**

|                | Name           |
| -------------- | -------------- |
| virtual | **[~LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md#function-~logformatter)**() =default |


## Public Functions Documentation

### function AasdkConsoleFormatter

```cpp
AasdkConsoleFormatter(
    bool useColors =true,
    bool showThreadId =false,
    bool showLocation =true
)
```


### function format

```cpp
virtual std::string format(
    const LogEntry & entry
) override
```


**Reimplements**: [aasdk::common::LogFormatter::format](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md#function-format)


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000