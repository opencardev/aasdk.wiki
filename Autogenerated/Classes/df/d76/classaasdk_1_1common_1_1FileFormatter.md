---
title: aasdk::common::FileFormatter
summary: File formatter optimized for log files. 

---

# aasdk::common::FileFormatter



File formatter optimized for log files. 


`#include <ModernLogger.hpp>`

Inherits from [aasdk::common::LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FileFormatter](/Classes/df/d76/classaasdk_1_1common_1_1FileFormatter.md#function-fileformatter)**() |
| virtual std::string | **[format](/Classes/df/d76/classaasdk_1_1common_1_1FileFormatter.md#function-format)**(const [LogEntry](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md) & entry) override |

## Additional inherited members

**Public Functions inherited from [aasdk::common::LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md)**

|                | Name           |
| -------------- | -------------- |
| virtual | **[~LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md#function-~logformatter)**() =default |


## Public Functions Documentation

### function FileFormatter

```cpp
FileFormatter()
```


### function format

```cpp
virtual std::string format(
    const LogEntry & entry
) override
```


**Reimplements**: [aasdk::common::LogFormatter::format](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md#function-format)


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000