---
title: aasdk::common::JsonFormatter
summary: JSON formatter for structured logging. 

---

# aasdk::common::JsonFormatter



JSON formatter for structured logging. 


`#include <ModernLogger.hpp>`

Inherits from [aasdk::common::LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[JsonFormatter](/Classes/d1/d16/classaasdk_1_1common_1_1JsonFormatter.md#function-jsonformatter)**(bool prettyPrint =false) |
| virtual std::string | **[format](/Classes/d1/d16/classaasdk_1_1common_1_1JsonFormatter.md#function-format)**(const [LogEntry](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md) & entry) override |

## Additional inherited members

**Public Functions inherited from [aasdk::common::LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md)**

|                | Name           |
| -------------- | -------------- |
| virtual | **[~LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md#function-~logformatter)**() =default |


## Public Functions Documentation

### function JsonFormatter

```cpp
JsonFormatter(
    bool prettyPrint =false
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

Updated on 2026-02-10 at 19:22:35 +0000