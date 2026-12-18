---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-widget-page-overview
title: ArkTS卡片界面开发概述
breadcrumb: 指南 > 应用框架 > Form Kit（卡片开发服务） > ArkTS卡片开发（推荐） > ArkTS卡片提供方开发指导 > ArkTS卡片UI界面开发 > ArkTS卡片界面开发概述
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:30+08:00
doc_updated_at: 2026-03-09
content_hash: sha256:f01bfe4382f317f1f4522309da9ddd453a7ec748e9af5537617c5e31dc091927
---

ArkTS卡片开发采用通用[ArkTS语言](learning-arkts.md)，开发者可以使用[ArkTS声明式开发范式](arkts-ui-development-overview.md)开发ArkTS卡片页面。

如下卡片页面由DevEco Studio模板自动生成，开发者可以根据自身的业务场景进行调整。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/0iRTfxHFTdmRd0CIKRM8sA/zh-cn_image_0000002810364094.png?HW-CC-KV=V1&HW-CC-Date=20261218T232730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BE6823B8A670258411D3D435E76401FE6F955EA26EEF6B7EDCE874CF68DC9FE)

## ArkTS卡片支持的页面能力

ArkTS卡片具备JS卡片的全量能力，并且新增了动效能力和自定义绘制的能力，支持[ArkTS声明式开发范式](arkts-ui-development-overview.md)的部分组件、事件、动效、数据管理、状态管理能力。

对于支持在ArkTS卡片UI界面中使用的接口，会添加“卡片能力”的标记，如：从API version 12开始，该接口支持在ArkTS卡片中使用。同时请留意卡片场景下的能力差异说明。

例如：以下说明表示CircleShape可在ArkTS卡片中使用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/YAedU3e-SD6QkCwO5WrX1g/zh-cn_image_0000002838523991.png?HW-CC-KV=V1&HW-CC-Date=20261218T232730Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A3971BF11EDF39044C8AF6477E2FA01B6630A1A4C55A0B1D64A17F403AAA21D)
