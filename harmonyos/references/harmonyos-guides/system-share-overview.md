---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/system-share-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 系统分享 > 概述
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:43+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:98aefcffcd4a9df96963f286db867024df7751f7902e11223d72bc56880e5b17
---

## 场景介绍

在手机设备中，分享框通过模态弹窗方式被拉起，效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/XO3RaRhOSS-BUVHJ0F6Lvw/zh-cn_image_0000002840626177.png?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=F086E87D904DE7A5765794BE8AF1EFA13D2E91452A0241786EBCAFDF1045A8C9)

在2in1设备上分享框通过Popup形式展示，效果如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/F9uk4Ou2S_W7PXWD46PQbg/zh-cn_image_0000002812586322.png?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=55E7A248C18112522B7CCED188A2759CB6D9D9950DC885BFE15A71E694D7E3FD)

1. 宿主应用可以分享一段文本、一个文件或一条备忘录到其他应用。
2. 宿主应用可以分享多个内容，如文本、图片等到其他应用。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/FrAlACMQToSxSYmfmD1iAg/zh-cn_image_0000002812746326.png?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC1EFCE9CB5702F6C9B9553A9BF0DD079B31FE89E2033A787153C7B45B464E56)

流程说明：

1. 宿主应用构造分享数据、构造ShareController以及注册分享面板状态监听（可选）。
2. 宿主应用拉起系统分享面板。
3. 用户可选择目标设备或者应用。
4. 目标应用处理分享数据，并关闭系统分享面板。

## 设计规范

宿主应用接入系统分享时，根据不同的内容类型，应选择恰当的分享方式。详细参见：[系统分享设计指南](../design-guides/share-0000001957076313.md)。
