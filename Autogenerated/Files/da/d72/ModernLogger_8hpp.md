---
title: include/aasdk/Common/ModernLogger.hpp

---

# include/aasdk/Common/ModernLogger.hpp



## Namespaces

| Name           |
| -------------- |
| **[aasdk](/Namespaces/d7/dc6/namespaceaasdk.md)**  |
| **[aasdk::common](/Namespaces/d6/d6a/namespaceaasdk_1_1common.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[aasdk::common::LogEntry](/Classes/db/d61/structaasdk_1_1common_1_1LogEntry.md)** <br>Log entry structure containing all relevant information.  |
| class | **[aasdk::common::LogFormatter](/Classes/d5/ded/classaasdk_1_1common_1_1LogFormatter.md)** <br>Log formatter interface for customizable output formats.  |
| class | **[aasdk::common::LogSink](/Classes/de/d8f/classaasdk_1_1common_1_1LogSink.md)** <br>Log sink interface for customizable output destinations.  |
| class | **[aasdk::common::ModernLogger](/Classes/d9/d75/classaasdk_1_1common_1_1ModernLogger.md)** <br>Modern logger for AASDK with comprehensive features.  |
| class | **[aasdk::common::AasdkConsoleFormatter](/Classes/d6/d0a/classaasdk_1_1common_1_1AasdkConsoleFormatter.md)** <br>Console formatter for AASDK logs.  |
| class | **[aasdk::common::JsonFormatter](/Classes/d1/d16/classaasdk_1_1common_1_1JsonFormatter.md)** <br>JSON formatter for structured logging.  |
| class | **[aasdk::common::FileFormatter](/Classes/df/d76/classaasdk_1_1common_1_1FileFormatter.md)** <br>File formatter optimized for log files.  |
| class | **[aasdk::common::ConsoleSink](/Classes/da/d03/classaasdk_1_1common_1_1ConsoleSink.md)** <br>Console sink for stdout/stderr output.  |
| class | **[aasdk::common::FileSink](/Classes/da/d21/classaasdk_1_1common_1_1FileSink.md)** <br>File sink with rotation support.  |
| class | **[aasdk::common::RemoteSink](/Classes/d8/d79/classaasdk_1_1common_1_1RemoteSink.md)** <br>Remote sink for network logging.  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[AASDK_LOG_TRACE](/Files/da/d72/ModernLogger_8hpp.md#define-aasdk-log-trace)**(category, message)  |
|  | **[AASDK_LOG_DEBUG](/Files/da/d72/ModernLogger_8hpp.md#define-aasdk-log-debug)**(category, message)  |
|  | **[AASDK_LOG_INFO](/Files/da/d72/ModernLogger_8hpp.md#define-aasdk-log-info)**(category, message)  |
|  | **[AASDK_LOG_WARN](/Files/da/d72/ModernLogger_8hpp.md#define-aasdk-log-warn)**(category, message)  |
|  | **[AASDK_LOG_ERROR](/Files/da/d72/ModernLogger_8hpp.md#define-aasdk-log-error)**(category, message)  |
|  | **[AASDK_LOG_FATAL](/Files/da/d72/ModernLogger_8hpp.md#define-aasdk-log-fatal)**(category, message)  |




## Macros Documentation

### define AASDK_LOG_TRACE

```cpp
#define AASDK_LOG_TRACE(
    category,
    message
)
aasdk::common::ModernLogger::getInstance().trace( \
        aasdk::common::LogCategory::category, \
        __PRETTY_FUNCTION__, \
        __FUNCTION__, \
        __FILE__, \
        __LINE__, \
        message)
```


### define AASDK_LOG_DEBUG

```cpp
#define AASDK_LOG_DEBUG(
    category,
    message
)
aasdk::common::ModernLogger::getInstance().debug( \
        aasdk::common::LogCategory::category, \
        __PRETTY_FUNCTION__, \
        __FUNCTION__, \
        __FILE__, \
        __LINE__, \
        message)
```


### define AASDK_LOG_INFO

```cpp
#define AASDK_LOG_INFO(
    category,
    message
)
aasdk::common::ModernLogger::getInstance().info( \
        aasdk::common::LogCategory::category, \
        __PRETTY_FUNCTION__, \
        __FUNCTION__, \
        __FILE__, \
        __LINE__, \
        message)
```


### define AASDK_LOG_WARN

```cpp
#define AASDK_LOG_WARN(
    category,
    message
)
aasdk::common::ModernLogger::getInstance().warn( \
        aasdk::common::LogCategory::category, \
        __PRETTY_FUNCTION__, \
        __FUNCTION__, \
        __FILE__, \
        __LINE__, \
        message)
```


### define AASDK_LOG_ERROR

```cpp
#define AASDK_LOG_ERROR(
    category,
    message
)
aasdk::common::ModernLogger::getInstance().error( \
        aasdk::common::LogCategory::category, \
        __PRETTY_FUNCTION__, \
        __FUNCTION__, \
        __FILE__, \
        __LINE__, \
        message)
```


### define AASDK_LOG_FATAL

```cpp
#define AASDK_LOG_FATAL(
    category,
    message
)
aasdk::common::ModernLogger::getInstance().fatal( \
        aasdk::common::LogCategory::category, \
        __PRETTY_FUNCTION__, \
        __FUNCTION__, \
        __FILE__, \
        __LINE__, \
        message)
```


## Source code

```cpp
/*
*  This file is part of aasdk library project.
*  Copyright (C) 2025 OpenCarDev Team
*
*  aasdk is free software: you can redistribute it and/or modify
*  it under the terms of the GNU General Public License as published by
*  the Free Software Foundation; either version 3 of the License, or
*  (at your option) any later version.

*  aasdk is distributed in the hope that it will be useful,
*  but WITHOUT ANY WARRANTY; without even the implied warranty of
*  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
*  GNU General Public License for more details.
*
*  You should have received a copy of the GNU General Public License
*  along with aasdk. If not, see <http://www.gnu.org/licenses/>.
*/

#pragma once

#include <memory>
#include <string>
#include <ostream>
#include <fstream>
#include <mutex>
#include <thread>
#include <queue>
#include <condition_variable>
#include <atomic>
#include <chrono>
#include <iostream>
#include <sstream>
#include <iomanip>
#include <map>
#include <functional>

namespace aasdk::common {

enum class LogLevel {
    TRACE = 0,
    DEBUG = 1,
    INFO = 2,
    WARN = 3,
    ERROR = 4,
    FATAL = 5
};

enum class LogCategory {
    SYSTEM,
    TRANSPORT,
    CHANNEL,
    USB,
    TCP,
    MESSENGER,
    PROTOCOL,
    AUDIO,
    VIDEO,
    INPUT,
    SENSOR,
    BLUETOOTH,
    WIFI,
    GENERAL,
    
    // Detailed Channel Categories
    CHANNEL_CONTROL,
    CHANNEL_BLUETOOTH,
    CHANNEL_MEDIA_SINK,
    CHANNEL_MEDIA_SOURCE,
    CHANNEL_INPUT_SOURCE,
    CHANNEL_SENSOR_SOURCE,
    CHANNEL_NAVIGATION,
    CHANNEL_PHONE_STATUS,
    CHANNEL_RADIO,
    CHANNEL_NOTIFICATION,
    CHANNEL_VENDOR_EXT,
    CHANNEL_WIFI_PROJECTION,
    CHANNEL_MEDIA_BROWSER,
    CHANNEL_PLAYBACK_STATUS,
    
    // Audio Channel Categories  
    AUDIO_GUIDANCE,
    AUDIO_MEDIA,
    AUDIO_SYSTEM,
    AUDIO_TELEPHONY,
    AUDIO_MICROPHONE,
    
    // Video Channel Categories
    VIDEO_SINK,
    VIDEO_CHANNEL
};

struct LogEntry {
    std::chrono::system_clock::time_point timestamp;
    LogLevel level;
    LogCategory category;
    std::string component;
    std::string function;
    std::string file;
    int line;
    std::thread::id threadId;
    std::string message;
    std::map<std::string, std::string> context;
};

class LogFormatter {
public:
    virtual ~LogFormatter() = default;
    virtual std::string format(const LogEntry& entry) = 0;
};

class LogSink {
public:
    virtual ~LogSink() = default;
    virtual void write(const std::string& formatted_message) = 0;
    virtual void flush() = 0;
};

class ModernLogger {
public:
    using Pointer = std::shared_ptr<ModernLogger>;
    
    static ModernLogger& getInstance();
    
    ~ModernLogger();
    
    // Configuration
    void setLevel(LogLevel level);
    void setCategoryLevel(LogCategory category, LogLevel level);
    void addSink(std::shared_ptr<LogSink> sink);
    void setFormatter(std::shared_ptr<LogFormatter> formatter);
    void setAsync(bool async);
    void setMaxQueueSize(size_t maxSize);
    
    // Logging methods
    void log(LogLevel level, LogCategory category, const std::string& component,
             const std::string& function, const std::string& file, int line,
             const std::string& message);
    
    void logWithContext(LogLevel level, LogCategory category, const std::string& component,
                       const std::string& function, const std::string& file, int line,
                       const std::string& message, const std::map<std::string, std::string>& context);
    
    // Convenience methods
    void trace(LogCategory category, const std::string& component, const std::string& function,
               const std::string& file, int line, const std::string& message);
    void debug(LogCategory category, const std::string& component, const std::string& function,
               const std::string& file, int line, const std::string& message);
    void info(LogCategory category, const std::string& component, const std::string& function,
              const std::string& file, int line, const std::string& message);
    void warn(LogCategory category, const std::string& component, const std::string& function,
              const std::string& file, int line, const std::string& message);
    void error(LogCategory category, const std::string& component, const std::string& function,
               const std::string& file, int line, const std::string& message);
    void fatal(LogCategory category, const std::string& component, const std::string& function,
               const std::string& file, int line, const std::string& message);
    
    // Control
    void flush();
    void shutdown();
    
    // Status
    size_t getQueueSize() const;
    size_t getDroppedMessages() const;

    // Verbose USB control (useful for AOAP debugging)
    void setVerboseUsb(bool enabled);
    bool isVerboseUsb() const;
    
    // Public method for checking if logging should happen
    bool shouldLog(LogLevel level, LogCategory category) const;
    // Utility methods
    static std::string levelToString(LogLevel level);
    static std::string categoryToString(LogCategory category);
    static LogLevel stringToLevel(const std::string& level);
    static LogCategory stringToCategory(const std::string& category);

private:
    ModernLogger();
    ModernLogger(const ModernLogger&) = delete;
    ModernLogger& operator=(const ModernLogger&) = delete;
    
    void processLogs();
    
    mutable std::mutex mutex_;
    LogLevel globalLevel_;
    std::map<LogCategory, LogLevel> categoryLevels_;
    std::vector<std::shared_ptr<LogSink>> sinks_;
    std::shared_ptr<LogFormatter> formatter_;
    std::atomic<bool> verboseUsbEnabled_;
    
    // Async processing
    bool async_;
    size_t maxQueueSize_;
    std::queue<LogEntry> logQueue_;
    std::thread workerThread_;
    std::condition_variable condition_;
    std::atomic<bool> shutdown_;
    std::atomic<size_t> droppedMessages_;
};

class AasdkConsoleFormatter : public LogFormatter {
public:
    AasdkConsoleFormatter(bool useColors = true, bool showThreadId = false, bool showLocation = true);
    
    std::string format(const LogEntry& entry) override;

private:
    std::string getLevelColor(LogLevel level) const;
    std::string getCategoryColor(LogCategory category) const;
    std::string resetColor() const;
    
    bool useColors_;
    bool showThreadId_;
    bool showLocation_;
};

class JsonFormatter : public LogFormatter {
public:
    JsonFormatter(bool prettyPrint = false);
    
    std::string format(const LogEntry& entry) override;

private:
    bool prettyPrint_;
};

class FileFormatter : public LogFormatter {
public:
    FileFormatter();
    
    std::string format(const LogEntry& entry) override;
};

class ConsoleSink : public LogSink {
public:
    ConsoleSink(bool useStderr = false);
    
    void write(const std::string& message) override;
    void flush() override;

private:
    bool useStderr_;
};

class FileSink : public LogSink {
public:
    FileSink(const std::string& filename, size_t maxSize = 10 * 1024 * 1024, size_t maxFiles = 5);
    ~FileSink();
    
    void write(const std::string& message) override;
    void flush() override;

private:
    void rotateFile();
    
    std::string filename_;
    std::ofstream file_;
    std::mutex fileMutex_;
    size_t maxSize_;
    size_t maxFiles_;
    size_t currentSize_;
};

class RemoteSink : public LogSink {
public:
    RemoteSink(const std::string& endpoint);
    
    void write(const std::string& message) override;
    void flush() override;

private:
    std::string endpoint_;
    std::queue<std::string> pendingMessages_;
    std::mutex queueMutex_;
};

} // namespace common

// Convenience macros for AASDK logging
#define AASDK_LOG_TRACE(category, message) \
    aasdk::common::ModernLogger::getInstance().trace( \
        aasdk::common::LogCategory::category, \
        __PRETTY_FUNCTION__, \
        __FUNCTION__, \
        __FILE__, \
        __LINE__, \
        message)

#define AASDK_LOG_DEBUG(category, message) \
    aasdk::common::ModernLogger::getInstance().debug( \
        aasdk::common::LogCategory::category, \
        __PRETTY_FUNCTION__, \
        __FUNCTION__, \
        __FILE__, \
        __LINE__, \
        message)

#define AASDK_LOG_INFO(category, message) \
    aasdk::common::ModernLogger::getInstance().info( \
        aasdk::common::LogCategory::category, \
        __PRETTY_FUNCTION__, \
        __FUNCTION__, \
        __FILE__, \
        __LINE__, \
        message)

#define AASDK_LOG_WARN(category, message) \
    aasdk::common::ModernLogger::getInstance().warn( \
        aasdk::common::LogCategory::category, \
        __PRETTY_FUNCTION__, \
        __FUNCTION__, \
        __FILE__, \
        __LINE__, \
        message)

#define AASDK_LOG_ERROR(category, message) \
    aasdk::common::ModernLogger::getInstance().error( \
        aasdk::common::LogCategory::category, \
        __PRETTY_FUNCTION__, \
        __FUNCTION__, \
        __FILE__, \
        __LINE__, \
        message)

#define AASDK_LOG_FATAL(category, message) \
    aasdk::common::ModernLogger::getInstance().fatal( \
        aasdk::common::LogCategory::category, \
        __PRETTY_FUNCTION__, \
        __FUNCTION__, \
        __FILE__, \
        __LINE__, \
        message)
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000
