---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/driverextensin-permission-request
title: 外设驱动访问权限
breadcrumb: 指南 > 系统 > 硬件 > Driver Development Kit（驱动开发服务） > 扩展外设基础驱动开发 > 外设驱动访问权限
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:58+08:00
doc_updated_at: 2026-11-18
content_hash: sha256:263313ae3c12ea0743a63b080e3f8934a6b1a7dcfdf7935797ba7f4dda29d514
---

扩展外设模块可通过绑定设备和驱动实现交互能力。出于安全管控要求，系统设备绑定驱动程序已实施权限保护机制。开发者在调用相关接口前，需提前申请“外设驱动访问权限”的能力开关。申请通过后，才能使用该能力。

## 配置流程

* 登录[HarmonyOs开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，选择“开发与服务”。
* 选择开发者管理ID、证书和Profile->APP ID->开放能力管理，点击选择应用下拉框，配置对应的应用，在下方搜索栏搜索输入外设驱动访问权限，最后点击“外设驱动访问权限”对应的“申请”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/aX-8TjdmRKeFUtaWb73eWA/zh-cn_image_0000002798152124.png?HW-CC-KV=V1&HW-CC-Date=20261201T091957Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC33C799ED7669DE2C0E27850358D83335D9E4F27E541680CF81B5311EC8FEC0)
* 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。（ 注：若当前应用申请驱动权限，无需填写AppId。）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/vBsZCQDsQyuD0RPIsaKSSg/zh-cn_image_0000002797992198.png?HW-CC-KV=V1&HW-CC-Date=20261201T091957Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3B9FDF5835DCAD395F3C9388407BADD624046E4E414B341177AA03465BA4D48)
* 返回“开放能力管理”页面，申请状态变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/X5EXEBIqQXmRnFse8Hz3bQ/zh-cn_image_0000002826632065.png?HW-CC-KV=V1&HW-CC-Date=20261201T091957Z&HW-CC-Expire=31536000000&HW-CC-Sign=615054001D282BBFEFFC1A17CE95ECDCF5316D20E0437171E17B6BD54FF96977)
* 申请通过后，申请状态从“申请中”会变为“已通过”，至此，应用已成功获取外设驱动访问权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/EDGL-UhhRTKIKt2bLqwp1A/zh-cn_image_0000002826512125.png?HW-CC-KV=V1&HW-CC-Date=20261201T091957Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3BD289F1191F6188E9F103121CE300754AE2C65BB4CBCDFB634D2D8FF26A48F)

## 权限申请限制

* 仅支持企业开发者申请，仅支持应用使用，不支持元服务。
* 绑定同AppId的驱动应用时无需填写AppId，绑定非自身驱动应用需填写AppId。
