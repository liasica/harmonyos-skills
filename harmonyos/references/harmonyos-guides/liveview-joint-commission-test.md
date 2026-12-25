---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-joint-commission-test
title: 接入联调测试
breadcrumb: 指南 > 应用服务 > Live View Kit（实况窗服务） > 开发准备 > 接入联调测试
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:34+08:00
doc_updated_at: 2026-06-27
content_hash: sha256:7dbd24730d97321a2594d91d3aa7e5d00bbaa965bbf2e97da48e82f3148f4587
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/XUAqFpicSrGK8xKH448Yqg/zh-cn_image_0000002812586102.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E874FAB2CBA43B02F0BA4D4A1EA32AEC9850F7629D5672B6F3A1F1CC72D0278)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/9sWhu3_TT1Gd8lwPDmk2CA/zh-cn_image_0000002812746106.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F21C9CCD96AE10180A824958BE81DDC7657AAAC2633DCBF281E0BB50E67F378)
