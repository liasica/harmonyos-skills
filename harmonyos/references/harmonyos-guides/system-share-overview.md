---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/system-share-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 系统分享 > 概述
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:22+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:87eecc65766f0e21555c568f8fa6958c774522ce796ebcae8e70d02882401359
---

## 场景介绍

在手机设备中，分享框通过模态弹窗方式被拉起，效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/a1I9KrU4SPuBqwC3y9pGnQ/zh-cn_image_0000002834386397.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=56D07E07CC2FCAB06306F0E05EE77756C14811D18E87579BBBBB6A92BB07E2B0)

在2in1设备上分享框通过Popup形式展示，效果如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/JKeoRBcpT9-jdwHmQNU3NQ/zh-cn_image_0000002805986708.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F5FCA9491AADA078C7FD1E91DFC5262C402B4171059F4EFB7EB133B8509DF1F)

1. 宿主应用可以分享一段文本、一个文件或一条备忘录到其他应用。
2. 宿主应用可以分享多个内容，如文本、图片等到其他应用。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/KAcAw7LARvGkulQU43V_EQ/zh-cn_image_0000002834466391.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C2BB142962523B3DDD4F0560E3BA0EF2C54BFC63B443BEDC7FC071AA2926713)

流程说明：

1. 宿主应用构造分享数据、构造ShareController以及注册分享面板状态监听（可选）。
2. 宿主应用拉起系统分享面板。
3. 用户可选择目标设备或者应用。
4. 目标应用处理分享数据，并关闭系统分享面板。

## 设计规范

宿主应用接入系统分享时，根据不同的内容类型，应选择恰当的分享方式。详细参见：[系统分享设计指南](../design-guides/share-0000001957076313.md)。
