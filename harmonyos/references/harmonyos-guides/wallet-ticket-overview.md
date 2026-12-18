---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-ticket-overview
title: 概述
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 活动/景点门票 > 概述
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:54+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:dfea71711160808922400386c502797fe75dad2339033793c8c361c347d95482
---

活动/景点门票即为特定活动（如比赛，演唱会等）或景点所制作的电子入场凭证，用户通过活动/景点门票可以在手机上进行快速验票，以提升验票体验、活动运营效率及服务满意度。

## 系统架构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/0JzwJ0e8RJiNH-1OzHfHxQ/zh-cn_image_0000002838525115.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A944B51BC6992DFF1CDD29AF286EC2911C6549E874457DE633FADDDC577A378)

| 角色 | 说明 |
| --- | --- |
| 开发者服务器 | 负责卡片管理的云侧实现。 |
| Wallet Kit服务器 | 提供服务器接口，用于开发者进行云云对接，推送卡片数据。 |
| 受理端POS | 提供扫码能力。 |
| 开发者客户端 | 负责卡片管理的端侧实现。 |
| 钱包App | 实现数字卡片业务能力。 |
| Wallet Kit框架 | 提供Wallet Kit对外接口。 |

## UI设计

### 活动/景点门票开通

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/GotMR-_USOeK8VA7jwjT9w/zh-cn_image_0000002838525135.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D6806CF55169D7716F0935A4369BA45F3D8CD1BFE3A21C10E3F57141F9800DC)

### 活动/景点门票展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/i7FDfeBcTRyLG6BTQQnbuQ/zh-cn_image_0000002810525232.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9A666B1EAA01E8B7CB14FCBF9C9FAB6BB735F5BB71AD631CE34DD6A0C7D53C6)

## 接入流程

开发者可以参考以下接入流程，完成活动/景点门票业务相关准备及场景化能力开发。

| 序号 | 步骤 | 说明 |
| --- | --- | --- |
| 1 | 应用开发准备 | 请先参考[应用开发准备](application-dev-overview.md)完成基本准备工作和指纹配置，再继续以下开发活动。 |
| 2 | 创建Wallet Kit服务 | 参考开发准备，[创建Wallet Kit服务](wallet-ticket-prepare.md#创建wallet-kit服务)。 |
| 3 | 开通活动/景点门票 | 开通卡片，参考[开通活动/景点门票](wallet-ticket-scene-open.md)章节。 |
| 4 | 查看活动/景点门票 | 查看卡片，参考[查看活动/景点门票](wallet-ticket-scene-view.md)章节。 |
| 5 | 更新活动/景点门票 | 更新卡片，参考[更新活动/景点门票](wallet-ticket-scene-update.md)章节。 |
| 6 | 删除活动/景点门票 | 删除卡片，参考[删除活动/景点门票](wallet-ticket-scene-delete.md)章节。 |
