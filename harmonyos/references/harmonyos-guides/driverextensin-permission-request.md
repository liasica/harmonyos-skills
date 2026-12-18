---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/driverextensin-permission-request
title: 外设驱动访问权限
breadcrumb: 指南 > 系统 > 硬件 > Driver Development Kit（驱动开发服务） > 扩展外设基础驱动开发 > 外设驱动访问权限
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:56+08:00
doc_updated_at: 2026-11-18
content_hash: sha256:afba43032421f6377b1ebed35547286e1ddebe7991da86d15e09d39f0cf740ce
---

扩展外设模块可通过绑定设备和驱动实现交互能力。出于安全管控要求，系统设备绑定驱动程序已实施权限保护机制。开发者在调用相关接口前，需提前申请“外设驱动访问权限”的能力开关。申请通过后，才能使用该能力。

## 配置流程

* 登录[HarmonyOs开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，选择“开发与服务”。
* 选择开发者管理ID、证书和Profile->APP ID->开放能力管理，点击选择应用下拉框，配置对应的应用，在下方搜索栏搜索输入外设驱动访问权限，最后点击“外设驱动访问权限”对应的“申请”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/8yZAqnksQZ6sxNeYOq0PyA/zh-cn_image_0000002810364356.png?HW-CC-KV=V1&HW-CC-Date=20261218T232756Z&HW-CC-Expire=31536000000&HW-CC-Sign=337B887AFE3E0AE84D04AF6D9F7ED20C916D7C355F62E8644D40AE1AD267EE9D)
* 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。（ 注：若当前应用申请驱动权限，无需填写AppId。）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/OlRmFJE6SWeBtVALPEMoBg/zh-cn_image_0000002838524253.png?HW-CC-KV=V1&HW-CC-Date=20261218T232756Z&HW-CC-Expire=31536000000&HW-CC-Sign=1829C0AC947B97C9FC80E764AA3940698FE8044D1D6D6244B391A8F74E37F839)
* 返回“开放能力管理”页面，申请状态变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/gPa1A2lWQ9uB4LAeOa2bVg/zh-cn_image_0000002810524352.png?HW-CC-KV=V1&HW-CC-Date=20261218T232756Z&HW-CC-Expire=31536000000&HW-CC-Sign=76140898C83550ED687F0DAC0DD3816C1F36B9CFC17B0755D89380ED18DAC7BC)
* 申请通过后，申请状态从“申请中”会变为“已通过”，至此，应用已成功获取外设驱动访问权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/kQJ8eSZhTau9x4PYVGiDNA/zh-cn_image_0000002838484285.png?HW-CC-KV=V1&HW-CC-Date=20261218T232756Z&HW-CC-Expire=31536000000&HW-CC-Sign=218BCF00E9BE375A300AB7ADA3795C1FE2B02F843E956EB592EF963E17F80F0A)

## 权限申请限制

* 仅支持企业开发者申请，仅支持应用使用，不支持元服务。
* 绑定同AppId的驱动应用时无需填写AppId，绑定非自身驱动应用需填写AppId。
