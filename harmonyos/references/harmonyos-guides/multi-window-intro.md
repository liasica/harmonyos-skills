---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multi-window-intro
title: 智慧多窗简介
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > 窗口管理 > 窗口模式 > 智慧多窗应用开发指导 > 智慧多窗简介
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:23+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:739cb82560997e7af307f718879bc0355a39ea6070b04de085ce45c450c48670
---

智慧多窗是一种多任务处理解决方案，它允许用户在同一时间、同一屏幕上以悬浮窗、分屏或全景多窗的方式同时运行多个应用窗口。在智慧多窗的显示模式下，用户可以根据自己的需求，合理安排应用窗口的位置和大小。

## 悬浮窗

悬浮窗是一种在设备屏幕上悬浮的非全屏应用窗口。一般用于在已有全屏任务运行的基础上，临时处理另一个任务，或短时间多任务并行使用。如浏览网页的同时回复消息。

针对手机，一个屏幕内最多支持显示一个悬浮窗；在折叠屏手机展开态、平板类设备上，一个屏幕内最多支持显示两个悬浮窗。在超出悬浮窗显示最大个数限制时，打开新的悬浮窗会替换未操作时长最久的悬浮窗。

### 悬浮窗的类型

**悬浮窗的常见类型主要分为如下两种：**

* 竖向悬浮窗：一般用于新闻资讯、社交以及购物类应用等场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/pkJlF7gjS2CvTcJls_YktQ/zh-cn_image_0000002838483887.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EACA3679E64648659BD3AA4A5DDFF81F927D61F0BE7D48B89D0EA5E7B84FFB4)
* 横向悬浮窗：主要用于横向游戏和视频全屏播放的场景。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/Ybpm_O0LSBWlTl1olYWPAQ/zh-cn_image_0000002810363960.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=10FF001AB2424E1849C7DB8026D29909F6CEE4477FEEF6C35C83FEC7C1CA30E9)

### 悬浮窗的触发及恢复方式

**悬浮窗的触发方式有以下几种：**

* 手势触发：应用全屏时从屏幕底部向上滑至右上方热区，松手后可开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/D3m6nvSZSHOFTxvLNUblUA/zh-cn_image_0000002838523857.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AF2FDBB100E4B1820DE453E421F55314B255630B0ACA4F88CC797BD5085B166)
* 通知消息下拉触发：在系统接收到通知消息未收起时，可直接下拉此通知消息开启悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/HNZ2D8CQQUm0jR2EEi1ntA/zh-cn_image_0000002810523956.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=6677A562FF3F927C82727A16DE28E77377B520C69C61019C5E9DEAADB7F28D59)
* 侧边Dock触发：侧滑调出侧边Dock栏，点击Dock上的应用，支持悬浮窗的应用以悬浮窗模式开启。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/3Oy-VbQyTmikZt-LW4BXVQ/zh-cn_image_0000002838483889.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=0682C2F0F6CB416BC144804C9F8AFE6DCEBC62E183E7DCF5446CAFB68BF101F1)
* 分屏切换悬浮窗，支持以下两种方式：

  + 分屏时，按住分屏应用顶部横条，拖拽到相应的热区，应用从分屏切换到悬浮窗模式。
  + 分屏时，点击顶部横条显示菜单，点击切换悬浮窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/3SNbjIQmTh6oPvgs0qdPbg/zh-cn_image_0000002810363962.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2BB5D030290B1F950FD64E3B0FCD4272F869B439E3C0C2F79465AAF398788CB)

**悬浮窗的恢复方式主要有以下两种：**

* 多任务中心中恢复：对于已开启悬浮窗模式的应用，在进入多任务中心时，悬浮窗应用同全屏应用一起显示在多任务中心，用户选择点击悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ji7P43WkTbqywxJVYRlHJw/zh-cn_image_0000002838523859.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C2DA7C8533E6E3AB7F95AEF7516BD299AF9F32DC5D302265CA1265B0A906214)
* 侧边条恢复：对于已开启悬浮窗模式的应用，其最小化后会暂存在屏幕上的侧边条中，点击或者长按侧边条可展开任务选择界面，选择点击侧边条中悬浮窗应用卡片时可恢复悬浮窗模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/taWOAfvbTJGkiDbGVL8JWQ/zh-cn_image_0000002810523958.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=07BCC321B851216A034393B83886E40A1195F3CD0345063C52063F07926B1677)

### 适配注意事项

* 针对在Tablet设备上运行的PC应用，不支持悬浮窗。

  当应用[module.json5配置文件](../doccenter-getting-started/module-configuration-file.md)中的设备类型[deviceTypes标签](module-configuration-file.md#devicetypes标签)包含"2in1"且不包含"phone"时，系统判定其为PC应用。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。

## 分屏

分屏一般用于两个应用长时间并行使用的场景。例如：边看购物攻略边浏览商品；边看视频边玩游戏；看学习类视频的同时做笔记等。

### 分屏的触发方式

* 分屏通过手势触发：应用全屏时，从屏幕底部向上滑至左上方热区，进入待分屏状态，点击桌面另一个支持分屏的应用图标或卡片，可形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/S71sCIVcR22GWveK81Vm_g/zh-cn_image_0000002838483891.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=C575B8F753ACABC8B4126A2D8D3CA1B64173ACE9294219C0832F23E954E56AD3)
* 应用自主启动分屏：除了通过手势触发分屏之外，应用可以自主选择启动分屏，具体步骤可见[应用内分屏](multi-window-support.md#应用内分屏)。
* 侧边Dock栏触发：长按Dock栏中的应用图标并拖出，和前台支持分屏的全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/RZlzsZjURh6OvFPt6By_xA/zh-cn_image_0000002810363964.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=89C5EE225F620EB8478A4625CE44D8BC3615A4A6F7B4F3CB0ABB1D33A9284E2C)
* 悬浮窗切分屏：按住悬浮窗顶部横条，拖到相应热区，悬浮窗和前台全屏应用形成分屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/U3zK30g5SoqR35nuaWLU-Q/zh-cn_image_0000002838523861.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=45712DF5B6E3C7CFC5EE572845D04C7AF68420264D42FE8AE4C5EB13E7FAAB54)

### 适配注意事项

* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。

## 全景多窗

从HarmonyOS 5.0.1开始，折叠机、部分Tablet设备支持全景多窗。

全景多窗旨在帮助用户在折叠机设备展开态时高效处理多个任务。通过全景多窗，用户可以突破物理屏幕的围墙，实现在同一屏幕上同时运行多个应用，并在这些应用之间快速切换。

全景多窗在折叠机设备上最多可支持三个窗口同时运行（部分Tablet设备最多可支持四个窗口）。

### 全景多窗的样式

目前全景多窗在双折叠设备上支持小窗口与大窗口两个档位显示，在三折叠与Tablet设备上支持小窗口、中窗口、大窗口三个档位显示，且窗口的档位与位置支持调节。

* 双折叠设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/SIctsD5BQ-6cPdmSWlAqWw/zh-cn_image_0000002810523960.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=D59C5504379D35096211ABF9A5FB2533B256F129F4FC97BCCA6FE969A06AF2ED)
* 三折叠与Tablet设备全景多窗窗口档位及窗口宽高比：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/itK1ja_wQQG4yCYiTdCfiQ/zh-cn_image_0000002838483893.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=520F0A620BEB1AF11B203F007500F63A88758057F0A4377E4B6EC85DA6629A99)
* 窗口状态分为平铺和侧身两种状态：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/wRrmL8ZCR36Iu_yzVcL0lw/zh-cn_image_0000002810363966.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C3F5A1D1132BB2707D9CEB7DC01B7C19453488302A058ADF8BC8693005674A1)

### 全景多窗的进入方式

* 全景多窗通过手势触发：

  应用全屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/8wZTcEn4SXSSNMJwRQKQ0A/zh-cn_image_0000002838523863.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8BECFC5A75475043D1C46C2978F365EBC36E42BC9A875011003495D6703ADC9)

  应用分屏时，从屏幕底部向上滑至上方中间热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/2Ct1EQ_7QZuij1hRLMIYMA/zh-cn_image_0000002810523962.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BBF2F000D1B54BD04B19F227D1B80B20814A6893BE4EE2310539A878EC6F12C)

  应用分屏时，从屏幕底部向上滑至左上方热区，点击桌面另一个支持全景多窗的应用图标或卡片，可形成三小窗全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/gcvr6PH1TrqbrS6JNycSXQ/zh-cn_image_0000002838483895.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=9002A18F25A8019184D680B61A389FDE7790E16EF510FD6DA3FC83681BF3E58A)
* 全景多窗通过顶部横条触发：

  应用全屏时，点击全屏应用顶部横条，选择“全景多窗”，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/aqEjCvGGQQ6IC1JloaCHsw/zh-cn_image_0000002810363968.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFEBF92D620CC972D9E582695ABC852A4DEB0BB85F3A5D4A4402288AED782434)

  应用分屏时，点击分屏应用顶部横条，选择“增加窗口”，点击桌面另一个支持全景多窗的应用图标或卡片，可形成全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/W4TegysISNmzk3kN0P18Gw/zh-cn_image_0000002838523865.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=01D722B3FCB697BF75589DAC7CAB5D91FBE511B12C3E9CF46F192B74790B395D)
* 全景多窗通过分屏拖拽触发：应用分屏时，调节分屏比例到相应热区，进入全景多窗。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/RJMa-i4TR9qA4Tsv01d1tA/zh-cn_image_0000002810523964.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE08BC76CAE61DA91581056767C090CEC03392896210E59D844FF73B05B0FB88)

### 适配注意事项

* 全景多窗侧身窗口为不可见窗口，可以通过监听[on('windowVisibilityChange')](../harmonyos-references/arkts-apis-window-window.md#onwindowvisibilitychange11)感知应用是否处于侧身。
* 在智慧多窗的显示模式下，窗口尺寸由系统决定，不受[WindowLimits](../harmonyos-references/arkts-apis-window-i.md#windowlimits11)约束。
* 在Tablet设备上，全景多窗不支持模拟器。
