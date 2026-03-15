---
title: include/aasdk/Channel/VendorExtension/IVendorExtensionServiceEventHandler.hpp

---

# include/aasdk/Channel/VendorExtension/IVendorExtensionServiceEventHandler.hpp



## Namespaces

| Name           |
| -------------- |
| **[aasdk](/Namespaces/d7/dc6/namespaceaasdk.md)**  |
| **[aasdk::channel](/Namespaces/db/d55/namespaceaasdk_1_1channel.md)**  |
| **[aasdk::channel::vendorextension](/Namespaces/d8/d87/namespaceaasdk_1_1channel_1_1vendorextension.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[aasdk::channel::vendorextension::IVendorExtensionServiceEventHandler](/Classes/d6/dd4/classaasdk_1_1channel_1_1vendorextension_1_1IVendorExtensionServiceEventHandler.md)**  |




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

#include <aap_protobuf/service/control/message/ChannelOpenRequest.pb.h>
#include "aasdk/Error/Error.hpp"

namespace aasdk::channel::vendorextension {


  class IVendorExtensionServiceEventHandler {
  public:
    typedef std::shared_ptr<IVendorExtensionServiceEventHandler> Pointer;

    IVendorExtensionServiceEventHandler() = default;

    virtual ~IVendorExtensionServiceEventHandler() = default;

    virtual void onChannelOpenRequest(const aap_protobuf::service::control::message::ChannelOpenRequest &request) = 0;

    virtual void onChannelError(const error::Error &e) = 0;
  };

}
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000
