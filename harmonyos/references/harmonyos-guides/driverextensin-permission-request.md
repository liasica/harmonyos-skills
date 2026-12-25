---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/driverextensin-permission-request
title: 外设驱动访问权限
breadcrumb: 指南 > 系统 > 硬件 > Driver Development Kit（驱动开发服务） > 扩展外设基础驱动开发 > 外设驱动访问权限
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:57+08:00
doc_updated_at: 2026-11-18
content_hash: sha256:1d5b96c71cc3bd1e1bab6205a4db2f888f5a47a136fd00eef0090695cc9c028e
---

扩展外设模块可通过绑定设备和驱动实现交互能力。出于安全管控要求，系统设备绑定驱动程序已实施权限保护机制。开发者在调用相关接口前，需提前申请“外设驱动访问权限”的能力开关。申请通过后，才能使用该能力。

## 配置流程

* 登录[HarmonyOs开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，选择“开发与服务”。
* 选择开发者管理ID、证书和Profile->APP ID->开放能力管理，点击选择应用下拉框，配置对应的应用，在下方搜索栏搜索输入外设驱动访问权限，最后点击“外设驱动访问权限”对应的“申请”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/8Wz9D_ZjTqS0NR80YjR7OQ/zh-cn_image_0000002840625357.png?HW-CC-KV=V1&HW-CC-Date=20261224T235957Z&HW-CC-Expire=31536000000&HW-CC-Sign=17265036953D303F5CE745EC6D4E254212AD67B33EEC07D204FD1CA42D3CBF03)
* 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。（ 注：若当前应用申请驱动权限，无需填写AppId。）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/Np0p5BE9Q3KaX9VB7Yi0Dg/zh-cn_image_0000002812585500.png?HW-CC-KV=V1&HW-CC-Date=20261224T235957Z&HW-CC-Expire=31536000000&HW-CC-Sign=585BB707D2C01AFDD8B3CDC387B0F4C561B91BCCF9FF5401BC848D22B476E0D9)
* 返回“开放能力管理”页面，申请状态变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/-szMPtgMRk6uOsR6pnIu2w/zh-cn_image_0000002812745504.png?HW-CC-KV=V1&HW-CC-Date=20261224T235957Z&HW-CC-Expire=31536000000&HW-CC-Sign=13EDA860FF3F8C631E3073882F3A19DE7B5982F4C4B8869D1038F3791DB12F1A)
* 申请通过后，申请状态从“申请中”会变为“已通过”，至此，应用已成功获取外设驱动访问权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/0P8-pg-xQ8iE5E1Rrg6dVw/zh-cn_image_0000002840745347.png?HW-CC-KV=V1&HW-CC-Date=20261224T235957Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5B0FD6CB8C909127F2F0A3A6DD1386F3E9CDC0CEA5AB95C972C2BE0F36FAADC)

## 权限申请限制

* 仅支持企业开发者申请，仅支持应用使用，不支持元服务。
* 绑定同AppId的驱动应用时无需填写AppId，绑定非自身驱动应用需填写AppId。
