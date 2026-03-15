---
title: include/aasdk/Transport/ITransport.hpp

---

# include/aasdk/Transport/ITransport.hpp



## Namespaces

| Name           |
| -------------- |
| **[aasdk](/Namespaces/d7/dc6/namespaceaasdk.md)**  |
| **[aasdk::transport](/Namespaces/de/dba/namespaceaasdk_1_1transport.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[aasdk::transport::ITransport](/Classes/db/d87/classaasdk_1_1transport_1_1ITransport.md)** <br>Abstract interface for bidirectional data transport (USB or TCP).  |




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

#include <memory>
#include <aasdk/Common/Data.hpp>
#include <aasdk/IO/Promise.hpp>


namespace aasdk::transport {

    class ITransport {
    public:
      using Pointer = std::shared_ptr<ITransport>;

      using ReceivePromise = io::Promise<common::Data>;

      using SendPromise = io::Promise<void>;

      ITransport() = default;

      virtual ~ITransport() = default;

      virtual void receive(size_t size, ReceivePromise::Pointer promise) = 0;

      virtual void send(common::Data data, SendPromise::Pointer promise) = 0;

      virtual void stop() = 0;
    };

}
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000
