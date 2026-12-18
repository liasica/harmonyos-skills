---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/system-share-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 系统分享 > 概述
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:52+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:faf78db4960a6eda545eb20af94ffc444bdc4fde1bd9a848abd096b9a74885d9
---

## 场景介绍

在手机设备中，分享框通过模态弹窗方式被拉起，效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/nIqmLl-gSYCqZQjXsV4ytg/zh-cn_image_0000002810365176.png?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BD61119CC1CBE4C8020EA9D01F0F26FE64E4761094915F2097BCF46D2E0E4E4)

在2in1设备上分享框通过Popup形式展示，效果如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/MFQDGvzdSyqprU51IvtFAQ/zh-cn_image_0000002838525075.png?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=82A4E1A6DA9D7E3FD70EE1A1403C0ADDF4EDF3D47B3B399937C5821AED0A0858)

1. 宿主应用可以分享一段文本、一个文件或一条备忘录到其他应用。
2. 宿主应用可以分享多个内容，如文本、图片等到其他应用。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/O8ZKa8nLQH2-Zr-cXuA62w/zh-cn_image_0000002810525172.png?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=08288D6925D987380CA3075B44F2EB8220EC47D303CBBFC3EA430A6CADD44BCF)

流程说明：

1. 宿主应用构造分享数据、构造ShareController以及注册分享面板状态监听（可选）。
2. 宿主应用拉起系统分享面板。
3. 用户可选择目标设备或者应用。
4. 目标应用处理分享数据，并关闭系统分享面板。

## 设计规范

宿主应用接入系统分享时，根据不同的内容类型，应选择恰当的分享方式。详细参见：[系统分享设计指南](../design-guides/share-0000001957076313.md)。
