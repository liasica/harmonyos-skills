---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/driverextensin-permission-request
title: 外设驱动访问权限
breadcrumb: 指南 > 系统 > 硬件 > Driver Development Kit（驱动开发服务） > 扩展外设基础驱动开发 > 外设驱动访问权限
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:23+08:00
doc_updated_at: 2026-11-18
content_hash: sha256:8b42de39241ef962e777faed401b9678040f7bc5831421cf70688336f61860a8
---

扩展外设模块可通过绑定设备和驱动实现交互能力。出于安全管控要求，系统设备绑定驱动程序已实施权限保护机制。开发者在调用相关接口前，需提前申请“外设驱动访问权限”的能力开关。申请通过后，才能使用该能力。

## 配置流程

* 登录[HarmonyOs开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，选择“开发与服务”。
* 选择开发者管理ID、证书和Profile->APP ID->开放能力管理，点击选择应用下拉框，配置对应的应用，在下方搜索栏搜索输入外设驱动访问权限，最后点击“外设驱动访问权限”对应的“申请”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/XMX4RpCJS6O1hG1E_3jcfQ/zh-cn_image_0000002843858225.png?HW-CC-KV=V1&HW-CC-Date=20261226T232823Z&HW-CC-Expire=31536000000&HW-CC-Sign=636C299F9BAC75F190AA55C09D87913C3BAA8518B8EE1388E4DEA6F41BBDB83D)
* 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。（ 注：若当前应用申请驱动权限，无需填写AppId。）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/KO6wamgiRd67DZJKz1og5Q/zh-cn_image_0000002843778245.png?HW-CC-KV=V1&HW-CC-Date=20261226T232823Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9603D061AEFB04D0EA3B702F5B4D4F5CB0AB3AC25F09F89C205F2EC1D5A96A1)
* 返回“开放能力管理”页面，申请状态变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/b_WZYqNKRc6iWaty-93ClQ/zh-cn_image_0000002815738454.png?HW-CC-KV=V1&HW-CC-Date=20261226T232823Z&HW-CC-Expire=31536000000&HW-CC-Sign=89B7D1904AFEE36D25695905B182EF8503657CF0573CB51C67B6D93EA5696C2D)
* 申请通过后，申请状态从“申请中”会变为“已通过”，至此，应用已成功获取外设驱动访问权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/Sqe2dDX1R4CrFVrvh3K0uA/zh-cn_image_0000002815578484.png?HW-CC-KV=V1&HW-CC-Date=20261226T232823Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A97727E8D0B8FEF7BA9D7EA8585800854DC609C1B2E0B46D83165FD386FE1AD)

## 权限申请限制

* 仅支持企业开发者申请，仅支持应用使用，不支持元服务。
* 绑定同AppId的驱动应用时无需填写AppId，绑定非自身驱动应用需填写AppId。
