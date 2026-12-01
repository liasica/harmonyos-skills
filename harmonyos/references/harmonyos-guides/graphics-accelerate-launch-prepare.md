---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-launch-prepare
title: 开发准备
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏启动加速服务 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:24+08:00
doc_updated_at: 2026-06-16
content_hash: sha256:72b8b0575df4f5accd4bf42dd32b6ad91d1332f38d108ced39e53b509887ca56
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/1IQkPdWUQgGbDVya-1EKXw/zh-cn_image_0000002797992532.png?HW-CC-KV=V1&HW-CC-Date=20261201T092023Z&HW-CC-Expire=31536000000&HW-CC-Sign=82D09482D3ABC18E6675288BC2B8BAFDF7B4696181D6778F746D20B3B6289DD8)
5. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/ADUjdOKFSwCfaVd05TpN8g/zh-cn_image_0000002826632399.png?HW-CC-KV=V1&HW-CC-Date=20261201T092023Z&HW-CC-Expire=31536000000&HW-CC-Sign=8064393B66EE25530CB0456713B9E1932C412F0075D98C44F757838CC8CF2F70)

   返回“开放能力管理”页面，申请状态显示“审核中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/zIVzMNWES22odEsv7rkIuw/zh-cn_image_0000002826512459.png?HW-CC-KV=V1&HW-CC-Date=20261201T092023Z&HW-CC-Expire=31536000000&HW-CC-Sign=B46DF604F5CA6BFC49573737E59F229395B202052808C88645C801586B699924)

   申请通过后，互动中心会发送通知给您，同时申请状态显示“已通过”，至此，应用已成功开启游戏启动加速服务开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/654S7cUGTZGsYESolkDcZw/zh-cn_image_0000002798152464.png?HW-CC-KV=V1&HW-CC-Date=20261201T092023Z&HW-CC-Expire=31536000000&HW-CC-Sign=2577086CD700620856D75F7E5DB392775A2CFB04CB48692AD3517DF3FE96393A)
