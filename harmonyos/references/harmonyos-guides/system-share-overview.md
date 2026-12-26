---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/system-share-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 系统分享 > 概述
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:09+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:421f622e76b966e9457b50681c7473569fe199d71e36f28b54fb84f2286da25c
---

## 场景介绍

在手机设备中，分享框通过模态弹窗方式被拉起，效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/rxpoBEHzT4iGLFdTwJylmw/zh-cn_image_0000002815739274.png?HW-CC-KV=V1&HW-CC-Date=20261226T232909Z&HW-CC-Expire=31536000000&HW-CC-Sign=2229DFD7D723AF3327EA7ADF20512CA5008D76425F33348B6359C183BC378F63)

在2in1设备上分享框通过Popup形式展示，效果如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/_6PDQ23qQVG7V2BPlwnTHA/zh-cn_image_0000002815579304.png?HW-CC-KV=V1&HW-CC-Date=20261226T232909Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3D7921D9CB6B290B5BA682E1BFA3B0895759680ABA0F1A006DF13ACFC3ADD62)

1. 宿主应用可以分享一段文本、一个文件或一条备忘录到其他应用。
2. 宿主应用可以分享多个内容，如文本、图片等到其他应用。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/vjXSiEATTRq2EmSxmRMMqA/zh-cn_image_0000002843859047.png?HW-CC-KV=V1&HW-CC-Date=20261226T232909Z&HW-CC-Expire=31536000000&HW-CC-Sign=420514562A66F0F42479217C535BE422FE46B59C2CC3B038DF08E74DA43CDDE8)

流程说明：

1. 宿主应用构造分享数据、构造ShareController以及注册分享面板状态监听（可选）。
2. 宿主应用拉起系统分享面板。
3. 用户可选择目标设备或者应用。
4. 目标应用处理分享数据，并关闭系统分享面板。

## 设计规范

宿主应用接入系统分享时，根据不同的内容类型，应选择恰当的分享方式。详细参见：[系统分享设计指南](../design-guides/share-0000001957076313.md)。
