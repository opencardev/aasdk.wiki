---
title: include/aasdk/Channel/MediaSink/Audio/Channel/TelephonyAudioChannel.hpp

---

# include/aasdk/Channel/MediaSink/Audio/Channel/TelephonyAudioChannel.hpp



## Namespaces

| Name           |
| -------------- |
| **[aasdk](/Namespaces/d7/dc6/namespaceaasdk.md)**  |
| **[aasdk::channel](/Namespaces/db/d55/namespaceaasdk_1_1channel.md)**  |
| **[aasdk::channel::mediasink](/Namespaces/d8/d0c/namespaceaasdk_1_1channel_1_1mediasink.md)**  |
| **[aasdk::channel::mediasink::audio](/Namespaces/d7/df3/namespaceaasdk_1_1channel_1_1mediasink_1_1audio.md)**  |
| **[aasdk::channel::mediasink::audio::channel](/Namespaces/df/da3/namespaceaasdk_1_1channel_1_1mediasink_1_1audio_1_1channel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[aasdk::channel::mediasink::audio::channel::TelephonyAudioChannel](/Classes/d8/df1/classaasdk_1_1channel_1_1mediasink_1_1audio_1_1channel_1_1TelephonyAudioChannel.md)**  |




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

#include "aasdk/Channel/MediaSink/Audio/AudioMediaSinkService.hpp"

namespace aasdk::channel::mediasink::audio::channel {
  using aasdk::channel::mediasink::audio::AudioMediaSinkService;


  class TelephonyAudioChannel : public AudioMediaSinkService {
  public:
    TelephonyAudioChannel(boost::asio::io_service::strand &strand, messenger::IMessenger::Pointer messenger);
  };
}
```


-------------------------------

Updated on 2026-03-15 at 09:02:41 +0000
