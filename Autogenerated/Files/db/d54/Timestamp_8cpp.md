---
title: src/Messenger/Timestamp.cpp

---

# src/Messenger/Timestamp.cpp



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

#include <boost/endian/conversion.hpp>
#include <aasdk/Messenger/Timestamp.hpp>


namespace aasdk::messenger {

  Timestamp::Timestamp(ValueType stamp)
      : stamp_(stamp) {

  }

  Timestamp::Timestamp(const common::DataConstBuffer &buffer) {
    const ValueType &timestampBig = reinterpret_cast<const ValueType &>(buffer.cdata[0]);
    stamp_ = boost::endian::big_to_native(timestampBig);
  }

  common::Data Timestamp::getData() const {
    const ValueType timestampBig = boost::endian::native_to_big(stamp_);
    const common::DataConstBuffer timestampBuffer(&timestampBig, sizeof(timestampBig));
    return common::createData(timestampBuffer);
  }

  Timestamp::ValueType Timestamp::getValue() const {
    return stamp_;
  }

}
```


-------------------------------

Updated on 2026-02-10 at 19:22:35 +0000
