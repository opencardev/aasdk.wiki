---
title: include/aasdk/Channel/GenericNotification/GenericNotificationService.hpp

---

# include/aasdk/Channel/GenericNotification/GenericNotificationService.hpp



## Namespaces

| Name           |
| -------------- |
| **[aasdk](/Namespaces/d7/dc6/namespaceaasdk.md)**  |
| **[aasdk::channel](/Namespaces/db/d55/namespaceaasdk_1_1channel.md)**  |
| **[aasdk::channel::genericnotification](/Namespaces/d7/d54/namespaceaasdk_1_1channel_1_1genericnotification.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[aasdk::channel::genericnotification::GenericNotificationService](/Classes/d7/dbf/classaasdk_1_1channel_1_1genericnotification_1_1GenericNotificationService.md)**  |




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
#include "IGenericNotificationService.hpp"


namespace aasdk::channel::genericnotification {


  class GenericNotificationService
      : public IGenericNotificationService,
        public Channel,
        public std::enable_shared_from_this<GenericNotificationService> {
  public:
    GenericNotificationService(boost::asio::io_service::strand &strand, messenger::IMessenger::Pointer messenger);

    // Senders and Receivers

    void receive(IGenericNotificationServiceEventHandler::Pointer eventHandler) override;

    void
    sendChannelOpenResponse(const aap_protobuf::service::control::message::ChannelOpenResponse &response,
                            SendPromise::Pointer promise) override;


  private:
    using std::enable_shared_from_this<GenericNotificationService>::shared_from_this;

    // Internal Message Handlers

    void
    messageHandler(messenger::Message::Pointer message, IGenericNotificationServiceEventHandler::Pointer eventHandler);

    void handleChannelOpenRequest(const common::DataConstBuffer &payload,
                                  IGenericNotificationServiceEventHandler::Pointer eventHandler);

  };

}
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000
