---
title: aasdk::transport

---

# aasdk::transport



## Namespaces

| Name           |
| -------------- |
| **[aasdk::transport::ut](/Namespaces/d5/d88/namespaceaasdk_1_1transport_1_1ut.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[aasdk::transport::DataSink](/Classes/de/d84/classaasdk_1_1transport_1_1DataSink.md)**  |
| class | **[aasdk::transport::ISSLWrapper](/Classes/d8/d08/classaasdk_1_1transport_1_1ISSLWrapper.md)**  |
| class | **[aasdk::transport::ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md)** <br>Abstract interface for bidirectional data transport (USB or TCP).  |
| class | **[aasdk::transport::SSLWrapper](/Classes/d3/d0f/classaasdk_1_1transport_1_1SSLWrapper.md)**  |
| class | **[aasdk::transport::TCPTransport](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md)** <br>Concrete [ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md) implementation for network-based communication via TCP.  |
| class | **[aasdk::transport::Transport](/Classes/d8/dec/classaasdk_1_1transport_1_1Transport.md)**  |
| class | **[aasdk::transport::USBTransport](/Classes/db/df3/classaasdk_1_1transport_1_1USBTransport.md)** <br>Concrete [ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md) implementation for USB bulk transfer communication.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| auto | **[sslErrorToString](/Namespaces/de/dba/namespaceaasdk_1_1transport.md#function-sslerrortostring)**(int sslErrorCode) |


## Functions Documentation

### function sslErrorToString

```cpp
static auto sslErrorToString(
    int sslErrorCode
)
```






-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000