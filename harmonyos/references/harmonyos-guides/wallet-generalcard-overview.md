---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-generalcard-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 通用凭证 > 概述
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:45+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:b2fb40abb7ada1e17452f0e680330ff655f4d23317c095e62d1d9c2cff1bc708
---

通用凭证为开发者提供了票券、会员卡、出行凭证等业务之外，没有明确且清晰业务划分的灵活选择，适用于预订凭证、行业资格证、服务预约单等多种场景。

该凭证支持标准的二维码展示与NFC能力，可将其保存至钱包，快速亮证核验通行。

通用凭证可帮助开发者以较低成本快速接入华为钱包，拓展更多垂直行业的电子化场景。用户将凭证保存至钱包后，不仅提升了使用粘性，也为开发者提供了持续触达用户的通道（如状态更新、服务提醒等），有助于提升服务完成率与用户复访意愿。

开发者可通过Wallet Kit快速接入通用凭证服务，商户可通过多种方式轻松将卡券集成到华为钱包中。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/voO5G7PiTrOIys_YTuM_vA/zh-cn_image_0000002812586362.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=4478D817F2C0179C7C7B7B2CBF60F705760DB1FAA629E2816E332833FC118B94)

| 角色 | 说明 |
| --- | --- |
| 开发者服务器 | 负责卡片管理的云侧实现。 |
| Wallet Kit服务器 | 提供服务器接口，用于开发者进行云云对接，推送卡片数据。 |
| 受理端POS | 提供扫码能力。 |
| 开发者客户端 | 负责卡片管理的端侧实现。 |
| 钱包App | 实现数字卡片业务能力。 |
| Wallet Kit框架 | 提供Wallet Kit对外接口。 |

## UI设计

### 通用凭证开通

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/rScPZ6VYQIqK-cLLVBpBlA/zh-cn_image_0000002812746390.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=63FBF09BDF051CF64E8646923A31F84B281856479189D2649E09B4C6FFA95810)

### 通用凭证展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/Ui4WnMFvRcWXgRuDMRi5Sw/zh-cn_image_0000002840746231.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCD9412878537C4947A2968106F20912DC88FB08C7F608512DEA5EE5B971CB5F)

## 接入流程

开发者可以参考以下接入流程，完成通用凭证业务相关准备及场景化能力开发。

| 序号 | 步骤 | 说明 |
| --- | --- | --- |
| 1 | 应用开发准备 | 请先参考[应用开发准备](application-dev-overview.md)完成基本准备工作和指纹配置，再继续以下开发活动。 |
| 2 | 创建Wallet Kit服务 | 参考开发准备，[创建Wallet Kit服务](wallet-generalcard-prepare.md#创建wallet-kit服务)。 |
| 3 | 开通通用凭证 | 开通卡片，参考[开通通用凭证](wallet-generalcard-scene-open.md)章节。 |
| 4 | 查看通用凭证 | 查看卡片，参考[查看通用凭证](wallet-generalcard-scene-view.md)章节。 |
| 5 | 更新通用凭证 | 更新卡片，参考[更新通用凭证](wallet-generalcard-scene-update.md)章节。 |
| 6 | 删除通用凭证 | 删除卡片，参考[删除通用凭证](wallet-generalcard-scene-delete.md)章节。 |
