---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/graphics-accelerate-launch-prepare
title: 开发准备
breadcrumb: 指南 > 图形 > Graphics Accelerate Kit（图形加速服务） > 游戏启动加速服务 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:59+08:00
doc_updated_at: 2026-06-16
content_hash: sha256:26d697db79ff4bedd93737ca1b9d4e2719a9f095d94654752a7420a853fab260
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/MmUgebrlSRCXFM3FdfCcTw/zh-cn_image_0000002806146150.png?HW-CC-KV=V1&HW-CC-Date=20261215T145759Z&HW-CC-Expire=31536000000&HW-CC-Sign=6024A3D8E1D57A3F3C4703C3739D65D4620CA08874F281F99AF6D9DA8A49E533)
5. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/1jhzN8srQVapvFdIBQ6GZQ/zh-cn_image_0000002834385909.png?HW-CC-KV=V1&HW-CC-Date=20261215T145759Z&HW-CC-Expire=31536000000&HW-CC-Sign=835690B33A81BEBFCCE9E6CE44FAD1954D655CD563463F11CB48E6B4C7FC5147)

   返回“开放能力管理”页面，申请状态显示“审核中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/HB2ORRnoSgCCRCZSqKjF2w/zh-cn_image_0000002805986220.png?HW-CC-KV=V1&HW-CC-Date=20261215T145759Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDC3AED60D73357A64A481EFF69BF618DDE78729290C3EF2EBC062DBFDBEDB1E)

   申请通过后，互动中心会发送通知给您，同时申请状态显示“已通过”，至此，应用已成功开启游戏启动加速服务开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/DTyu0HUZTwiTw49NyVcSfg/zh-cn_image_0000002834465903.png?HW-CC-KV=V1&HW-CC-Date=20261215T145759Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C9344CC8ED40B6891685170C555F1B0D90DA534B79BFE0BD1C789C510A6F696)
