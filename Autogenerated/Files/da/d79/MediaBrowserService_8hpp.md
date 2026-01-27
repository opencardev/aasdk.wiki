---
title: include/aasdk/Channel/MediaBrowser/MediaBrowserService.hpp

---

# include/aasdk/Channel/MediaBrowser/MediaBrowserService.hpp



## Namespaces

| Name           |
| -------------- |
| **[aasdk](/Namespaces/d7/dc6/namespaceaasdk.md)**  |
| **[aasdk::channel](/Namespaces/db/d55/namespaceaasdk_1_1channel.md)**  |
| **[aasdk::channel::mediabrowser](/Namespaces/d6/d1e/namespaceaasdk_1_1channel_1_1mediabrowser.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[aasdk::channel::mediabrowser::MediaBrowserService](/Classes/dd/deb/classaasdk_1_1channel_1_1mediabrowser_1_1MediaBrowserService.md)**  |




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

#include "aasdk/Channel/Channel.hpp"
#include "IMediaBrowserService.hpp"


namespace aasdk::channel::mediabrowser {


  class MediaBrowserService
      : public IMediaBrowserService, public Channel, public std::enable_shared_from_this<MediaBrowserService> {
  public:
    MediaBrowserService(boost::asio::io_service::strand &strand, messenger::IMessenger::Pointer messenger);

    // Senders and Receivers

    void receive(IMediaBrowserServiceEventHandler::Pointer eventHandler) override;

    void
    sendChannelOpenResponse(const aap_protobuf::service::control::message::ChannelOpenResponse &response,
                            SendPromise::Pointer promise) override;


  private:
    using std::enable_shared_from_this<MediaBrowserService>::shared_from_this;

    // Internal Message Handlers

    void messageHandler(messenger::Message::Pointer message, IMediaBrowserServiceEventHandler::Pointer eventHandler);

    void handleChannelOpenRequest(const common::DataConstBuffer &payload,
                                  IMediaBrowserServiceEventHandler::Pointer eventHandler);

  };

}
```


-------------------------------

Updated on 2026-01-27 at 22:19:48 +0000
