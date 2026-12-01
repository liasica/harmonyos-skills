---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/system-share-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 系统分享 > 概述
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:49+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:5da5e5bacb6d61a36b15ef5f5299547c3b625f8a6976da28bb03199929b68b39
---

## 场景介绍

在手机设备中，分享框通过模态弹窗方式被拉起，效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/Mldq28NsRi6zbn0BLI1s4w/zh-cn_image_0000002826632885.png?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFCDF011B9D00FCAA596F60C58CC1C98B4372B6F30F7B4FDF35D175D1CAFBC58)

在2in1设备上分享框通过Popup形式展示，效果如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/F_mYyWatQrK-7J5x8e1IUQ/zh-cn_image_0000002826512943.png?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=F366F179B6B70843A1183038BDFEAFDC0D5DDC630CF5C915714699F8814F8C6D)

1. 宿主应用可以分享一段文本、一个文件或一条备忘录到其他应用。
2. 宿主应用可以分享多个内容，如文本、图片等到其他应用。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/1Jb8dBFITkSPzOzo3TkOWw/zh-cn_image_0000002798152948.png?HW-CC-KV=V1&HW-CC-Date=20261201T092049Z&HW-CC-Expire=31536000000&HW-CC-Sign=471E1630EFEA04E4D1625582A1EC0F17C89AA72A66ED1CAE0465DDA3B06CB416)

流程说明：

1. 宿主应用构造分享数据、构造ShareController以及注册分享面板状态监听（可选）。
2. 宿主应用拉起系统分享面板。
3. 用户可选择目标设备或者应用。
4. 目标应用处理分享数据，并关闭系统分享面板。

## 设计规范

宿主应用接入系统分享时，根据不同的内容类型，应选择恰当的分享方式。详细参见：[系统分享设计指南](../design-guides/share-0000001957076313.md)。
