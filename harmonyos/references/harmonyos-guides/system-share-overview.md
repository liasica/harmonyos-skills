---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/system-share-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 系统分享 > 概述
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:53+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:412458542640c75494f12559bc8a7b435959e99406201237604e7dee36d7a2cb
---

## 场景介绍

在手机设备中，分享框通过模态弹窗方式被拉起，效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/jtdTlsgvRBWKTU3sbg98hQ/zh-cn_image_0000002829708291.png?HW-CC-KV=V1&HW-CC-Date=20261209T043853Z&HW-CC-Expire=31536000000&HW-CC-Sign=947081397F5B144241FD50005390CD95421B27AE45F8E944B444F45F15EBF225)

在2in1设备上分享框通过Popup形式展示，效果如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/6xcg_wTiTg63v4oWgci-cQ/zh-cn_image_0000002829748233.png?HW-CC-KV=V1&HW-CC-Date=20261209T043853Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EA52240B6A6AE680AF2C8B71292FBC29E4A6ECD5D0372A7ED0B0851F53F56EA)

1. 宿主应用可以分享一段文本、一个文件或一条备忘录到其他应用。
2. 宿主应用可以分享多个内容，如文本、图片等到其他应用。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/pPmbJHMkQU-a2oZ7kdHogQ/zh-cn_image_0000002801308378.png?HW-CC-KV=V1&HW-CC-Date=20261209T043853Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE2CB13097E63FAB42B3F9AABCC4B3488CE80772D55E31B1B5740CD0DFBAFAE0)

流程说明：

1. 宿主应用构造分享数据、构造ShareController以及注册分享面板状态监听（可选）。
2. 宿主应用拉起系统分享面板。
3. 用户可选择目标设备或者应用。
4. 目标应用处理分享数据，并关闭系统分享面板。

## 设计规范

宿主应用接入系统分享时，根据不同的内容类型，应选择恰当的分享方式。详细参见：[系统分享设计指南](../design-guides/share-0000001957076313.md)。
