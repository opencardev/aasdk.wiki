---
title: aasdk::common::ModernLogger
summary: Modern logger for AASDK with comprehensive features. 

---

# aasdk::common::ModernLogger



Modern logger for AASDK with comprehensive features. 


`#include <ModernLogger.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| using std::shared_ptr< [ModernLogger](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md) > | **[Pointer](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#using-pointer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [ModernLogger](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md) & | **[getInstance](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-getinstance)**() |
| std::string | **[levelToString](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-leveltostring)**([LogLevel](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-loglevel) level) |
| std::string | **[categoryToString](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-categorytostring)**([LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) category) |
| [LogLevel](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-loglevel) | **[stringToLevel](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-stringtolevel)**(const std::string & level) |
| [LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) | **[stringToCategory](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-stringtocategory)**(const std::string & category) |
| | **[~ModernLogger](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-~modernlogger)**() |
| void | **[setLevel](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-setlevel)**([LogLevel](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-loglevel) level) |
| void | **[setCategoryLevel](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-setcategorylevel)**([LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) category, [LogLevel](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-loglevel) level) |
| void | **[addSink](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-addsink)**(std::shared_ptr< [LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md) > sink) |
| void | **[setFormatter](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-setformatter)**(std::shared_ptr< [LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md) > formatter) |
| void | **[setAsync](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-setasync)**(bool async) |
| void | **[setMaxQueueSize](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-setmaxqueuesize)**(size_t maxSize) |
| void | **[log](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-log)**([LogLevel](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-loglevel) level, [LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) category, const std::string & component, const std::string & function, const std::string & file, int line, const std::string & message) |
| void | **[logWithContext](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-logwithcontext)**([LogLevel](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-loglevel) level, [LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) category, const std::string & component, const std::string & function, const std::string & file, int line, const std::string & message, const std::map< std::string, std::string > & context) |
| void | **[trace](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-trace)**([LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) category, const std::string & component, const std::string & function, const std::string & file, int line, const std::string & message) |
| void | **[debug](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-debug)**([LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) category, const std::string & component, const std::string & function, const std::string & file, int line, const std::string & message) |
| void | **[info](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-info)**([LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) category, const std::string & component, const std::string & function, const std::string & file, int line, const std::string & message) |
| void | **[warn](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-warn)**([LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) category, const std::string & component, const std::string & function, const std::string & file, int line, const std::string & message) |
| void | **[error](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-error)**([LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) category, const std::string & component, const std::string & function, const std::string & file, int line, const std::string & message) |
| void | **[fatal](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-fatal)**([LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) category, const std::string & component, const std::string & function, const std::string & file, int line, const std::string & message) |
| void | **[flush](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-flush)**() |
| void | **[shutdown](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-shutdown)**() |
| size_t | **[getQueueSize](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-getqueuesize)**() const |
| size_t | **[getDroppedMessages](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-getdroppedmessages)**() const |
| void | **[setVerboseUsb](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-setverboseusb)**(bool enabled) |
| bool | **[isVerboseUsb](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-isverboseusb)**() const |
| bool | **[shouldLog](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md#function-shouldlog)**([LogLevel](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-loglevel) level, [LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) category) const |

## Public Types Documentation

### using Pointer

```cpp
using aasdk::common::ModernLogger::Pointer =  std::shared_ptr<ModernLogger>;
```


## Public Functions Documentation

### function getInstance

```cpp
static ModernLogger & getInstance()
```


### function levelToString

```cpp
static std::string levelToString(
    LogLevel level
)
```


### function categoryToString

```cpp
static std::string categoryToString(
    LogCategory category
)
```


### function stringToLevel

```cpp
static LogLevel stringToLevel(
    const std::string & level
)
```


### function stringToCategory

```cpp
static LogCategory stringToCategory(
    const std::string & category
)
```


### function ~ModernLogger

```cpp
~ModernLogger()
```


### function setLevel

```cpp
void setLevel(
    LogLevel level
)
```


### function setCategoryLevel

```cpp
void setCategoryLevel(
    LogCategory category,
    LogLevel level
)
```


### function addSink

```cpp
void addSink(
    std::shared_ptr< LogSink > sink
)
```


### function setFormatter

```cpp
void setFormatter(
    std::shared_ptr< LogFormatter > formatter
)
```


### function setAsync

```cpp
void setAsync(
    bool async
)
```


### function setMaxQueueSize

```cpp
void setMaxQueueSize(
    size_t maxSize
)
```


### function log

```cpp
void log(
    LogLevel level,
    LogCategory category,
    const std::string & component,
    const std::string & function,
    const std::string & file,
    int line,
    const std::string & message
)
```


### function logWithContext

```cpp
void logWithContext(
    LogLevel level,
    LogCategory category,
    const std::string & component,
    const std::string & function,
    const std::string & file,
    int line,
    const std::string & message,
    const std::map< std::string, std::string > & context
)
```


### function trace

```cpp
void trace(
    LogCategory category,
    const std::string & component,
    const std::string & function,
    const std::string & file,
    int line,
    const std::string & message
)
```


### function debug

```cpp
void debug(
    LogCategory category,
    const std::string & component,
    const std::string & function,
    const std::string & file,
    int line,
    const std::string & message
)
```


### function info

```cpp
void info(
    LogCategory category,
    const std::string & component,
    const std::string & function,
    const std::string & file,
    int line,
    const std::string & message
)
```


### function warn

```cpp
void warn(
    LogCategory category,
    const std::string & component,
    const std::string & function,
    const std::string & file,
    int line,
    const std::string & message
)
```


### function error

```cpp
void error(
    LogCategory category,
    const std::string & component,
    const std::string & function,
    const std::string & file,
    int line,
    const std::string & message
)
```


### function fatal

```cpp
void fatal(
    LogCategory category,
    const std::string & component,
    const std::string & function,
    const std::string & file,
    int line,
    const std::string & message
)
```


### function flush

```cpp
void flush()
```


### function shutdown

```cpp
void shutdown()
```


### function getQueueSize

```cpp
size_t getQueueSize() const
```


### function getDroppedMessages

```cpp
size_t getDroppedMessages() const
```


### function setVerboseUsb

```cpp
void setVerboseUsb(
    bool enabled
)
```


### function isVerboseUsb

```cpp
bool isVerboseUsb() const
```


### function shouldLog

```cpp
bool shouldLog(
    LogLevel level,
    LogCategory category
) const
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000