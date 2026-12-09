---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/driverextensin-permission-request
title: 外设驱动访问权限
breadcrumb: 指南 > 系统 > 硬件 > Driver Development Kit（驱动开发服务） > 扩展外设基础驱动开发 > 外设驱动访问权限
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:07+08:00
doc_updated_at: 2026-11-18
content_hash: sha256:1feb92cc7d6d2d719fe717473d1c79b7a959c92e1c02b025d90c7b02d6d2c917
---

扩展外设模块可通过绑定设备和驱动实现交互能力。出于安全管控要求，系统设备绑定驱动程序已实施权限保护机制。开发者在调用相关接口前，需提前申请“外设驱动访问权限”的能力开关。申请通过后，才能使用该能力。

## 配置流程

* 登录[HarmonyOs开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，选择“开发与服务”。
* 选择开发者管理ID、证书和Profile->APP ID->开放能力管理，点击选择应用下拉框，配置对应的应用，在下方搜索栏搜索输入外设驱动访问权限，最后点击“外设驱动访问权限”对应的“申请”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/w9E4Ta27SviKdWBLBbxXAg/zh-cn_image_0000002829707459.png?HW-CC-KV=V1&HW-CC-Date=20261209T043807Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAB717C30785D011A3560603E8AC0CCCD922ACA6E2FAA23BD4FAC4777C85C909)
* 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。（ 注：若当前应用申请驱动权限，无需填写AppId。）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/D9wUAYZkQmm7HCoeakGd8A/zh-cn_image_0000002829747401.png?HW-CC-KV=V1&HW-CC-Date=20261209T043807Z&HW-CC-Expire=31536000000&HW-CC-Sign=614272CB6BAA5C210E419E892F308A2E5F18B32696B31950A8DB5CBE65B6D749)
* 返回“开放能力管理”页面，申请状态变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/Yl5wco3aSN2c_11rbttzFQ/zh-cn_image_0000002801307550.png?HW-CC-KV=V1&HW-CC-Date=20261209T043807Z&HW-CC-Expire=31536000000&HW-CC-Sign=211B60BE9750673D4722A05FE85F46B5FD7DA2E0A86588272133217EB1CE9F62)
* 申请通过后，申请状态从“申请中”会变为“已通过”，至此，应用已成功获取外设驱动访问权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/z6-y9dcVQaqqpKxcpfPQ-Q/zh-cn_image_0000002801147602.png?HW-CC-KV=V1&HW-CC-Date=20261209T043807Z&HW-CC-Expire=31536000000&HW-CC-Sign=A56CA1EC44A98FDEC36E4F4BE63926E41B61F519F01AFA947ECF92306E5C9E39)

## 权限申请限制

* 仅支持企业开发者申请，仅支持应用使用，不支持元服务。
* 绑定同AppId的驱动应用时无需填写AppId，绑定非自身驱动应用需填写AppId。
