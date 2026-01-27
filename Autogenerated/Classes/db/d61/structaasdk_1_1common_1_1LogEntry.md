---
title: aasdk::common::LogEntry
summary: Log entry structure containing all relevant information. 

---

# aasdk::common::LogEntry



Log entry structure containing all relevant information. 


`#include <ModernLogger.hpp>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| std::chrono::system_clock::time_point | **[timestamp](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md#variable-timestamp)**  |
| [LogLevel](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-loglevel) | **[level](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md#variable-level)**  |
| [LogCategory](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md#enum-logcategory) | **[category](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md#variable-category)**  |
| std::string | **[component](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md#variable-component)**  |
| std::string | **[function](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md#variable-function)**  |
| std::string | **[file](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md#variable-file)**  |
| int | **[line](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md#variable-line)**  |
| std::thread::id | **[threadId](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md#variable-threadid)**  |
| std::string | **[message](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md#variable-message)**  |
| std::map< std::string, std::string > | **[context](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md#variable-context)**  |

## Public Attributes Documentation

### variable timestamp

```cpp
std::chrono::system_clock::time_point timestamp;
```


### variable level

```cpp
LogLevel level;
```


### variable category

```cpp
LogCategory category;
```


### variable component

```cpp
std::string component;
```


### variable function

```cpp
std::string function;
```


### variable file

```cpp
std::string file;
```


### variable line

```cpp
int line;
```


### variable threadId

```cpp
std::thread::id threadId;
```


### variable message

```cpp
std::string message;
```


### variable context

```cpp
std::map< std::string, std::string > context;
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000