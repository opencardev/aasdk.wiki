---
title: src/Messenger/FrameType.cpp

---

# src/Messenger/FrameType.cpp



## Namespaces

| Name           |
| -------------- |
| **[aasdk](/Namespaces/d7/dc6/namespaceaasdk.md)**  |
| **[aasdk::messenger](/Namespaces/df/de1/namespaceaasdk_1_1messenger.md)**  |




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

#include <aasdk/Messenger/FrameType.hpp>

namespace aasdk {
  namespace messenger {

    std::string frameTypeToString(FrameType frameType) {
      switch (frameType) {
        case FrameType::MIDDLE:
          return "MIDDLE";
        case FrameType::FIRST:
          return "FIRST";
        case FrameType::LAST:
          return "LAST";
        case FrameType::BULK:
          return "BULK";
        default:
          return "(null)";
      }
    }

  }
}
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000
