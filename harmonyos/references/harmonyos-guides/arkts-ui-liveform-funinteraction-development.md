---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-liveform-funinteraction-development
title: 趣味交互类型互动卡片开发指导
breadcrumb: 指南 > 应用框架 > Form Kit（卡片开发服务） > ArkTS卡片开发（推荐） > 互动卡片开发 > 趣味交互类型互动卡片开发指导
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:35+08:00
doc_updated_at: 2026-11-18
content_hash: sha256:ff9c53ac9fed06f1de1275bba5cf21eebd6eab3737f2d9085468de9047c9d2f8
---

从API version 20开始，支持趣味交互类型互动卡片。当前仅支持基于[快游戏](../doccenter-games/games-quickgame-interact-card-0000002317894952.md)开发的卡片小游戏，互动卡片默认处于非激活态，当用户点击卡片时，卡片切换为激活态，并开始游戏。在游戏过程中，用户可以点击“暂停”按钮进入暂停态。在暂停态，用户可以通过“继续游戏”和“停止游戏”按钮选择返回激活态继续游戏，或者结束游戏。

## 基本概念

趣味交互类型互动卡片主要包含三个状态：激活态、暂停态和非激活态，分别对应游戏进行、游戏暂停、游戏结束。

### 激活态

在此状态下，卡片UI由卡片提供方基于快游戏所开发的卡片小游戏页面承载。此时系统支持游戏内容渲染到卡片自身渲染区域之外的“破框”效果。

**图1** 趣味交互类型互动卡片激活态

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/-lyyMBFWT1SiO4OjMV6GTw/zh-cn_image_0000002812585260.gif?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AF36EBAAE4317941821186E05305A9B28A0BB974DF4DE7220DC8D770CD03CB7)

### 暂停态

在此状态下，卡片UI由卡片提供方widgetCard.ets中的内容所承载。同时系统在卡片上默认展示“继续游戏”和“停止游戏”按钮。

**图2** 趣味交互类型互动卡片暂停态

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/x0RgLz88TvqWMmBEpC0g-g/zh-cn_image_0000002812745262.jpg?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AAA77654CEF97F9C0CC443519E27D1149D6F963713847202BF50EE568FD7425)

### 非激活态

即普通卡片状态，在此状态下，卡片与普通卡片行为无异，遵循既有的卡片开发规范，卡片UI由卡片提供方widgetCard.ets中的内容所承载。

**图3** 趣味交互类型互动卡片非激活态

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/LCC1XnvJSyyrQ3TxBeVMPg/zh-cn_image_0000002840745107.jpg?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=322C032A04A46B78BC97C3154D1D566332D9B7D9261F72260AC908EB9A83B716)

## 约束与限制

1. 用户与卡片交互时，例如点击、长按、拖拽等，卡片的交互响应热区始终与卡片自身渲染区域等大。即使动效渲染区域大于卡片自身渲染区域，超出部分也仅做UI呈现，不响应交互事件。
2. 激活态时，卡片自身渲染区域范围内交互事件由卡片提供方开发的卡片小游戏页面响应；其他状态下交互事件由卡片提供方开发的普通卡片响应。
3. 同一时刻，全局只支持一个卡片进行趣味交互，即仅支持一个卡片处于激活态或暂停态。用户点击卡片，切换卡片进入激活态时，其他趣味交互类型互动卡片强制切换为非激活态。
4. 其他设计规范和约束请参考创新互动卡片[开发指导](../doccenter-games/games-quickgame-interact-card-dev-0000002318054796.md)。

## 开发指导

游戏内容具体开发可参考创新互动卡片[开发指导](../doccenter-games/games-quickgame-interact-card-dev-0000002318054796.md)。

端侧卡片配置开发可参考[趣味交互类型互动卡片配置](arkts-ui-widget-configuration.md#funinteractionparams标签)。
