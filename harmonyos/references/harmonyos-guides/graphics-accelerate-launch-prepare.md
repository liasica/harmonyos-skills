---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-launch-prepare
title: 开发准备
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏启动加速服务 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:46+08:00
doc_updated_at: 2026-06-16
content_hash: sha256:6da58f3da5ab077d91eee15dadc28c1fe20b4b1b466f5ae8ef68ceaae3f6bbca
---

请先参考[应用开发准备](application-dev-overview.md)完成基本准备工作，再继续以下开发准备项。

## 申请游戏启动加速服务开放能力

基于安全考虑，系统侧对游戏启动加速服务功能做了权限保护处理，使用相关接口开发者需先提交“游戏启动加速服务”能力开关的申请，在申请通过后，再使用该能力开关。

### 审核规则

1. 仅对游戏类应用开放。
2. 游戏冷启动时长需大于5秒。

### 申请步骤

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请游戏启动加速服务功能的应用。
3. 进入“项目设置 > 开放能力管理”页面。
4. 点击“游戏启动加速服务”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/C5NWTBekThuIXjmcvIY1jA/zh-cn_image_0000002815578818.png?HW-CC-KV=V1&HW-CC-Date=20261226T232846Z&HW-CC-Expire=31536000000&HW-CC-Sign=37B34488FCEB5262A2B043B91D8B062201AA556730C84376E57F24CE9BDAB00A)
5. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/L-ZmwV4aREOm_UZj228Ncg/zh-cn_image_0000002843858561.png?HW-CC-KV=V1&HW-CC-Date=20261226T232846Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C405B5AFC3888130F8A12066A8A82DE746EFA4AB14C26F50329B1C451300889)

   返回“开放能力管理”页面，申请状态显示“审核中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/iwdPk8i1S8Wqg1S1RGWwyw/zh-cn_image_0000002843778581.png?HW-CC-KV=V1&HW-CC-Date=20261226T232846Z&HW-CC-Expire=31536000000&HW-CC-Sign=E75BE3B14B3D301C95667C97B73FE1B56369BE6B0619A7AAFFC9460E04106A7E)

   申请通过后，互动中心会发送通知给您，同时申请状态显示“已通过”，至此，应用已成功开启游戏启动加速服务开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/e4TlKCCCSf29sOgGD-7G6g/zh-cn_image_0000002815738790.png?HW-CC-KV=V1&HW-CC-Date=20261226T232846Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ED923CB315E6E90784DBE9FE8620344CDE06F38BF12084C18336544B21E2495)
