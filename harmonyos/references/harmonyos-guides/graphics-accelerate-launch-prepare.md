---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-launch-prepare
title: 开发准备
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏启动加速服务 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:20+08:00
doc_updated_at: 2026-06-16
content_hash: sha256:00f04872579f7381e83367cfd4b0e70c4a19bdd439535428a183745ea6bca8b1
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/2-gVocYkRGWfMiOXYNGahQ/zh-cn_image_0000002840745681.png?HW-CC-KV=V1&HW-CC-Date=20261225T000020Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6FCA267C1E564F1B5EB94BC419A9453802412ED8ADDA5D00F3F5722BF6644B4)
5. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/EUA3ipqOSlyW2ax0rC4dcg/zh-cn_image_0000002840625693.png?HW-CC-KV=V1&HW-CC-Date=20261225T000020Z&HW-CC-Expire=31536000000&HW-CC-Sign=9179C80AC5E4AB10A69D4257EF4EE35A453C4E004ED8C6603CF4150ACA4DAFB0)

   返回“开放能力管理”页面，申请状态显示“审核中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/FmKQ1gLbTyqDOOJf-fo1qg/zh-cn_image_0000002812585836.png?HW-CC-KV=V1&HW-CC-Date=20261225T000020Z&HW-CC-Expire=31536000000&HW-CC-Sign=7486F252E8EA62E43620A1480FB4B4758046D2531D738A10EFAE6E7B7630BE3D)

   申请通过后，互动中心会发送通知给您，同时申请状态显示“已通过”，至此，应用已成功开启游戏启动加速服务开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/hbvBCv3TR2qkxSatyA5Mpw/zh-cn_image_0000002812745840.png?HW-CC-KV=V1&HW-CC-Date=20261225T000020Z&HW-CC-Expire=31536000000&HW-CC-Sign=7057AFBA6C33EA023713E2A2C60B1FB23D2732C0ACB13F5AD6ED7A3BC7D350B2)
