---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-travel-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 出行凭证 > 概述
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:54+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:866033b06ecfd60752b23a9c0b178af7bca794ee8c7bdae9a576261dc99ba292
---

出行凭证即在用户购买机票或车票后所产生的电子乘车凭据，用户可在华为钱包中方便查看。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/lb47zXjbRDK02SRATverQg/zh-cn_image_0000002838525115.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=5137C78E3439906370DFAB159C32A4E4E669A21C377A384783FC3013111DC94C)

| 角色 | 说明 |
| --- | --- |
| 开发者服务器 | 负责卡片管理的云侧实现。 |
| Wallet Kit服务器 | 提供服务器接口，用于开发者进行云云对接，推送卡片数据。 |
| 受理端POS | 提供扫码能力。 |
| 开发者客户端 | 负责卡片管理的端侧实现。 |
| 钱包App | 实现数字卡片业务能力。 |
| Wallet Kit框架 | 提供Wallet Kit对外接口。 |

## UI设计

### 出行凭证开通

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/7FtZZbllRvCsIYgHhulaJA/zh-cn_image_0000002810365230.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B8F85900EC1EB19B86DB2C903E80820B03A0C94DBF640599821D4B7D2762B62)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/NCIjkbyNQ8ayPWfkfOfGVA/zh-cn_image_0000002838525129.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=298BEF6A68AFE66D74D9196EFC2CE5C8E22719895EB7B54F09B424A94DC4EBF0)

### 出行凭证展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/aArKojueTqCvLyMdFRPz3w/zh-cn_image_0000002810525226.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=19FDF44F1D3A2BF62253291BC24C3B22879BBC24269D2385A471242C650AE033)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/6uGAgYM0RtmV4G3Tes4Rog/zh-cn_image_0000002838485159.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=573E505CFEB4CFAEC7DD2CB01E825060275BEDCEB4E0381D27AF61F671B692D5)

## 接入流程

开发者可以参考以下接入流程，完成出行凭证业务相关准备及场景化能力开发。

| 序号 | 步骤 | 说明 |
| --- | --- | --- |
| 1 | 应用开发准备 | 请先参考[应用开发准备](application-dev-overview.md)完成基本准备工作和指纹配置，再继续以下开发活动。 |
| 2 | 创建Wallet Kit服务 | 参考开发准备，[创建Wallet Kit服务](wallet-travel-prepare.md#创建wallet-kit服务)。 |
| 3 | 开通出行凭证 | 开通卡片，参考[开通出行凭证](wallet-travel-scene-open.md)章节。 |
| 4 | 查看出行凭证 | 查看卡片，参考[查看出行凭证](wallet-travel-scene-view.md)章节。 |
| 5 | 更新出行凭证 | 更新卡片，参考[更新出行凭证](wallet-travel-scene-update.md)章节。 |
| 6 | 删除出行凭证 | 删除卡片，参考[删除出行凭证](wallet-travel-scene-delete.md)章节。 |
