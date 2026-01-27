---
title: include/aasdk/Channel/MediaBrowser/IMediaBrowserServiceEventHandler.hpp

---

# include/aasdk/Channel/MediaBrowser/IMediaBrowserServiceEventHandler.hpp



## Namespaces

| Name           |
| -------------- |
| **[aasdk](/Namespaces/d7/dc6/namespaceaasdk.md)**  |
| **[aasdk::channel](/Namespaces/db/d55/namespaceaasdk_1_1channel.md)**  |
| **[aasdk::channel::mediabrowser](/Namespaces/d6/d1e/namespaceaasdk_1_1channel_1_1mediabrowser.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[aasdk::channel::mediabrowser::IMediaBrowserServiceEventHandler](/Classes/df/dd3/classaasdk_1_1channel_1_1mediabrowser_1_1IMediaBrowserServiceEventHandler.md)**  |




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

namespace aasdk::channel::mediabrowser {


  class IMediaBrowserServiceEventHandler {
  public:
    typedef std::shared_ptr<IMediaBrowserServiceEventHandler> Pointer;

    IMediaBrowserServiceEventHandler() = default;

    virtual ~IMediaBrowserServiceEventHandler() = default;

    virtual void onChannelOpenRequest(const aap_protobuf::service::control::message::ChannelOpenRequest &request) = 0;

    virtual void onChannelError(const error::Error &e) = 0;
  };

}
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000
