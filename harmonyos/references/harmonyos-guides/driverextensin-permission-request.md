---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/driverextensin-permission-request
title: 外设驱动访问权限
breadcrumb: 指南 > 系统 > 硬件 > Driver Development Kit（驱动开发服务） > 扩展外设基础驱动开发 > 外设驱动访问权限
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:37+08:00
doc_updated_at: 2026-11-18
content_hash: sha256:0934c290d50a60f154d5b9b98b5ae2c5ab6159b1f71216991a458f742fa087eb
---

扩展外设模块可通过绑定设备和驱动实现交互能力。出于安全管控要求，系统设备绑定驱动程序已实施权限保护机制。开发者在调用相关接口前，需提前申请“外设驱动访问权限”的能力开关。申请通过后，才能使用该能力。

## 配置流程

* 登录[HarmonyOs开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，选择“开发与服务”。
* 选择开发者管理ID、证书和Profile->APP ID->开放能力管理，点击选择应用下拉框，配置对应的应用，在下方搜索栏搜索输入外设驱动访问权限，最后点击“外设驱动访问权限”对应的“申请”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/1D6L3SncQmS4sppBIurLIA/zh-cn_image_0000002834385569.png?HW-CC-KV=V1&HW-CC-Date=20261215T145737Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E3DB46062258D6482AA47B572E0DE3E611C6FCC57661D6A15A7D653573A18D3)
* 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。（ 注：若当前应用申请驱动权限，无需填写AppId。）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/iPBNHVgjQQ-JGpThjrpKyQ/zh-cn_image_0000002805985880.png?HW-CC-KV=V1&HW-CC-Date=20261215T145737Z&HW-CC-Expire=31536000000&HW-CC-Sign=48E5EC7A76E55D750A4F1787A66646B3569769BFC80099796509AF794C6BFD0C)
* 返回“开放能力管理”页面，申请状态变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/HR7QGF04QHyyycRxkhdzhQ/zh-cn_image_0000002834465563.png?HW-CC-KV=V1&HW-CC-Date=20261215T145737Z&HW-CC-Expire=31536000000&HW-CC-Sign=568894651BF905B6C0AD2D4B8562A859D68067C6D09226FE34BF4560D12EAA43)
* 申请通过后，申请状态从“申请中”会变为“已通过”，至此，应用已成功获取外设驱动访问权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/iM7PW4wQS9Wa4uW1WIuWqw/zh-cn_image_0000002806145814.png?HW-CC-KV=V1&HW-CC-Date=20261215T145737Z&HW-CC-Expire=31536000000&HW-CC-Sign=46FC71DFAEE82C0E01BB9DCF34032792CCB7E4CB6759CE6709CFCAB2A7FF7C8D)

## 权限申请限制

* 仅支持企业开发者申请，仅支持应用使用，不支持元服务。
* 绑定同AppId的驱动应用时无需填写AppId，绑定非自身驱动应用需填写AppId。
