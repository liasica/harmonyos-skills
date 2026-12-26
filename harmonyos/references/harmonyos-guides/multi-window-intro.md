---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multi-window-intro
title: 智慧多窗简介
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > 窗口管理 > 窗口模式 > 智慧多窗应用开发指导 > 智慧多窗简介
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:54+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:e8bf1ff5304725d3686ff401f2d8c3bfde1d7e01ea86fe369efa877cf3e7dc32
---

智慧多窗是一种多任务处理解决方案，它允许用户在同一时间、同一屏幕上以悬浮窗、分屏或全景多窗的方式同时运行多个应用窗口。在智慧多窗的显示模式下，用户可以根据自己的需求，合理安排应用窗口的位置和大小。

## 悬浮窗

悬浮窗是一种在设备屏幕上悬浮的非全屏应用窗口。一般用于在已有全屏任务运行的基础上，临时处理另一个任务，或短时间多任务并行使用。如浏览网页的同时回复消息。

针对手机，一个屏幕内最多支持显示一个悬浮窗；在折叠屏手机展开态、平板类设备上，一个屏幕内最多支持显示两个悬浮窗。在超出悬浮窗显示最大个数限制时，打开新的悬浮窗会替换未操作时长最久的悬浮窗。

### 悬浮窗的类型

**悬浮窗的常见类型主要分为如下两种：**

* 竖向悬浮窗：一般用于新闻资讯、社交以及购物类应用等场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/XkYFdi0GSyi9kskcjA1aTA/zh-cn_image_0000002815578086.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=E74B63B158CB45B78CD0D11BDA1068C2542D5F32ADBD54FCCC692DDD8B846E13)
* 横向悬浮窗：主要用于横向游戏和视频全屏播放的场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/_G6hMq2LSbG6QcEX-BirTQ/zh-cn_image_0000002843857829.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=083844786CF41555398CF45D137ADE5533825ADC97E81BEC1415D8AF97BF76A0)

### 悬浮窗的触发及恢复方式

**悬浮窗的触发方式有以下几种：**

* 手势触发：应用全屏时从屏幕底部向上滑至右上方热区，松手后可开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/_6NrHP_sTauLmLhIuSsDYA/zh-cn_image_0000002843777847.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4B4F55477B6B5A3D987EA2D7DAFFE9CEAA2AEEB3E38DFE8D1378E6EC923688A)
* 通知消息下拉触发：在系统接收到通知消息未收起时，可直接下拉此通知消息开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/R_IEn1v3RA2aoBu7x07EeQ/zh-cn_image_0000002815738058.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=69D50540E8044D62895D0A01EE638D2A18DD5A5D7C25ABE67DDCEE563BB37DF8)
* 侧边Dock触发：侧滑调出侧边Dock栏，点击Dock上的应用，支持悬浮窗的应用以悬浮窗模式开启。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/4Qt-Sg3USCyatsPu1MOwEg/zh-cn_image_0000002815578088.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=04D97566C9D7387334B4002C057285E384A5D2FF0854984BA8DCED0D67701106)
* 分屏切换悬浮窗，支持以下两种方式：

  + 分屏时，按住分屏应用顶部横条，拖拽到相应的热区，应用从分屏切换到悬浮窗模式。
  + 分屏时，点击顶部横条显示菜单，点击切换悬浮窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/3paDHfNKSZC-QIHQ6oSfFA/zh-cn_image_0000002843857831.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEA130F4DD1FCD4D98FF2F3776C07FE9752E0D430CD8AE97C32C8BEF17EE21BD)

**悬浮窗的恢复方式主要有以下两种：**

* 多任务中心中恢复：对于已开启悬浮窗模式的应用，在进入多任务中心时，悬浮窗应用同全屏应用一起显示在多任务中心，用户选择点击悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/-qDDXosxS22vzAJ0WkrREw/zh-cn_image_0000002843777849.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=28D9C8D866FED7A3CFC65364356444B67A8ADF3171EA2646B6E5DA5D3567EAD9)
* 侧边条恢复：对于已开启悬浮窗模式的应用，其最小化后会暂存在屏幕上的侧边条中，点击或者长按侧边条可展开任务选择界面，选择点击侧边条中悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/NmAiZbhuRem32ZQwbP0MkQ/zh-cn_image_0000002815738060.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=B49E4EE4BF40EEA1E2568A7EA1F77DE79F794C07619E6AA76D881F76D04E1019)

### 适配注意事项

* 针对在Tablet设备上运行的PC应用，不支持悬浮窗。

  当应用[module.json5配置文件](../doccenter-getting-started/module-configuration-file.md)中的设备类型[deviceTypes标签](module-configuration-file.md#devicetypes标签)包含"2in1"且不包含"phone"时，系统判定其为PC应用。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。

## 分屏

分屏一般用于两个应用长时间并行使用的场景。例如：边看购物攻略边浏览商品；边看视频边玩游戏；看学习类视频的同时做笔记等。

### 分屏的触发方式

* 分屏通过手势触发：应用全屏时，从屏幕底部向上滑至左上方热区，进入待分屏状态，点击桌面另一个支持分屏的应用图标或卡片，可形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/h31eow4yT2-k0J7gLbu9rQ/zh-cn_image_0000002815578090.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=411C0F87C8593878DF324836C45EE455B61F0DFF92FA0E0774DDC1DF4BC93E1A)
* 应用自主启动分屏：除了通过手势触发分屏之外，应用可以自主选择启动分屏，具体步骤可见[应用内分屏](multi-window-support.md#应用内分屏)。
* 侧边Dock栏触发：长按Dock栏中的应用图标并拖出，和前台支持分屏的全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/-4bcsXptSnKWoWJR9YblDw/zh-cn_image_0000002843857833.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=B035BB47D00C9ED51D93D4940EEF20D0BBABB88B7DA22D7C865C6CD0DDA04FF6)
* 悬浮窗切分屏：按住悬浮窗顶部横条，拖到相应热区，悬浮窗和前台全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/XokRE5soTmCy8JlViyLU-Q/zh-cn_image_0000002843777851.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB2334F1C1AAF31D550A68D9EAF557ED415C5DF80E979025EB5B26673197E5C9)

### 适配注意事项

* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。

## 全景多窗

从HarmonyOS 5.0.1开始，折叠机、部分Tablet设备支持全景多窗。

全景多窗旨在帮助用户在折叠机设备展开态时高效处理多个任务。通过全景多窗，用户可以突破物理屏幕的围墙，实现在同一屏幕上同时运行多个应用，并在这些应用之间快速切换。

全景多窗在折叠机设备上最多可支持三个窗口同时运行（部分Tablet设备最多可支持四个窗口）。

### 全景多窗的样式

目前全景多窗在双折叠设备上支持小窗口与大窗口两个档位显示，在三折叠与Tablet设备上支持小窗口、中窗口、大窗口三个档位显示，且窗口的档位与位置支持调节。

* 双折叠设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/oYpI6NX3Spa3SfO0e1dJUQ/zh-cn_image_0000002815738062.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=19F4E0256CE791188323407F0ABD8C2E9CD08FECB4F135D4E60FF345B797B73F)
* 三折叠与Tablet设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/YDBLGZoYRWKy1S-zCVxgFA/zh-cn_image_0000002815578092.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F18D5BD32C7DE4843D362A8EDA98822E740205F46C75694193A5BFF4E0E423A0)
* 窗口状态分为平铺和侧身两种状态：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/P-n6z45mQ1iawJo8Q7yqhw/zh-cn_image_0000002843857835.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF2AC55509B9E67A364F59B642B1E17E6FC1EFF964E582004ADFCAF013B154E1)

### 全景多窗的进入方式

* 全景多窗通过手势触发：

  应用全屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/FUK85I1uQAKb1HyXSTDryQ/zh-cn_image_0000002843777853.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F93A7ECCDE8FBD7B4E894BC56ED94DFD3D404B9418A9BF2927D0A341DC747D36)

  应用分屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/I6luzIBSRIGXL97pa9_lOQ/zh-cn_image_0000002815738064.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=985808374924E4E1F63D4BD8C200EEFF7C9A8FB0A59B0E06CBD01680778905DE)

  应用分屏时，从屏幕底部向上滑至左上方热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成三小窗全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/jvrbNX4cR_u3WRqgt6V9yQ/zh-cn_image_0000002815578094.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=37FB178B351A5A0FF4980EC76B6209B2E10EE8BED98F58EC26BAF0854895B3A8)
* 全景多窗通过顶部横条触发：

  应用全屏时，点击全屏应用顶部横条，选择“全景多窗”，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/RQqAFdR0Rj-GZWDN9RyRtw/zh-cn_image_0000002843857837.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=B89935C54AB94300026534B5D2EA8B1F3CBE9DFD77DCBEDEC20FA5F2AC677A46)

  应用分屏时，点击分屏应用顶部横条，选择“增加窗口”，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/VGm5RJYpSXmbX9-EvLZYEA/zh-cn_image_0000002843777855.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5CECAC892E880826392DD17574B17B484B3B58103F7717B66DC734B1EFA7964)
* 全景多窗通过分屏拖拽触发：应用分屏时，调节分屏比例到相应热区，进入全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/GV7jQsviR_KgxBbds2gf2Q/zh-cn_image_0000002815738066.png?HW-CC-KV=V1&HW-CC-Date=20261226T232754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3342AF670EB53B97BA0D6973116A4EA68891B56F6FA9A8253C1AE24FB878E43)

### 适配注意事项

* 全景多窗侧身窗口为不可见窗口，可以通过监听[on('windowVisibilityChange')](../harmonyos-references/arkts-apis-window-window.md#onwindowvisibilitychange11)感知应用是否处于侧身。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。
* 在Tablet设备上，全景多窗不支持模拟器。
