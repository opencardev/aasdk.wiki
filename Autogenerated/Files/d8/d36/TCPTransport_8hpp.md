---
title: include/aasdk/Transport/TCPTransport.hpp

---

# include/aasdk/Transport/TCPTransport.hpp



## Namespaces

| Name           |
| -------------- |
| **[aasdk](/Namespaces/d7/dc6/namespaceaasdk.md)**  |
| **[aasdk::transport](/Namespaces/de/dba/namespaceaasdk_1_1transport.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[aasdk::transport::TCPTransport](/Classes/d1/dc1/classaasdk_1_1transport_1_1TCPTransport.md)** <br>Concrete [ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md) implementation for network-based communication via TCP.  |




## Source code

```cpp
// This file is part of aasdk library project.
// Copyright (C) 2018 f1x.studio (Michal Szwaj)
// Copyright (C) 2024 CubeOne (Simon Dean - simon.dean@cubeone.co.uk)
// Copyright (C) 2026 OpenCarDev (Matthew Hilton - matthilton2005@gmail.com)
//
// aasdk is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation; either version 3 of the License, or
// (at your option) any later version.
//
// aasdk is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Public License for more details.
//
// You should have received a copy of the GNU General Public License
// along with aasdk. If not, see <http://www.gnu.org/licenses/>.

#pragma once

#include <aasdk/TCP/ITCPEndpoint.hpp>
#include <aasdk/Transport/Transport.hpp>


namespace aasdk::transport {

    class TCPTransport : public Transport {
    public:
      TCPTransport(boost::asio::io_service &ioService, tcp::ITCPEndpoint::Pointer tcpEndpoint);

      void stop() override;

    private:
      void enqueueReceive(common::DataBuffer buffer) override;

      void enqueueSend(SendQueue::iterator queueElement) override;

      void sendHandler(SendQueue::iterator queueElement, const error::Error &e);

      tcp::ITCPEndpoint::Pointer tcpEndpoint_;
    };

}
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000
