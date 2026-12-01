---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-joint-commission-test
title: 接入联调测试
breadcrumb: 指南 > 应用服务 > Live View Kit（实况窗服务） > 开发准备 > 接入联调测试
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:39+08:00
doc_updated_at: 2026-06-27
content_hash: sha256:c5cd985ead255fe562a24dd9cb13c9eaa5a43cd74c26991b0eea1f3074fb9fba
---

若开发者需要在设备上调试、验证实况窗，可通过“调测设备管理”入口，添加设备进行调测。添加到调测名单中的设备，不做本地构建实况窗权限的校验。

调测设备管理能力可用于应用实况窗场景上线前的用户验证，开发者可将用户设备添加至调测设备列表中，以体验应用即将上线的实况窗场景。

**在调测设备上对实况窗充分测试后，开发者可申请开通实况窗正式权限**（在申请权限时，请在附件中一并提交调测设备联调的交互效果截图）。

## 约束和限制

* 添加的调测设备管理名单数据，系统将在24小时内处理并生效，调测权限有效期与Push Token有效期保持一致。
* 调测设备管理需根据Push Token添加调测设备，每个应用可添加的设备上限为100。

## 添加调测设备

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，点击“开发与服务”，在项目列表中找到开发者的项目，通过“增长 > 推送服务 > 配置”导航到“配置”页签。
2. 选择开发者的应用，点击实况窗-调测设备管理，根据[Push Token](push-get-token.md)添加调测设备后即可进行接入调测。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/IcFEqy0IQi-A2qWOAmq4Zw/zh-cn_image_0000002826512723.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=D525F1139EA270D9150C19E6F33F1B355C5281799CB6C17D9EB1276AE32FA89D)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/4DRxebSJQIaT0NuoGYgJSg/zh-cn_image_0000002798152728.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DBD95A6752FB0C62F619F1A108EB74F759A1F016C3B4A1DB665BE0078CFC352)
