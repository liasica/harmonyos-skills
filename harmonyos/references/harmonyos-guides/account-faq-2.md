---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-2
title: 1001502014 应用未申请scopes或permissions权限的可能原因和解决方法
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > Account Kit常见问题 > 1001502014 应用未申请scopes或permissions权限的可能原因和解决方法
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:28+08:00
doc_updated_at: 2026-07-03
content_hash: sha256:068577d96dbc282d60ce98f8e44641a301bb42c300d258a33925226d50dcc6de
---

**问题现象**

调用接口报错1001502014 应用未申请scopes或permissions权限。

**可能原因**

1. 没有申请对应的账号权限。
2. 权限申请成功后，最迟会在25小时后生效。
3. 使用[获取风险等级](account-get-risklevel-introduction.md)能力，但未申请获取风险等级权限。

**解决措施**

1. 申请对应权限，请见[申请账号权限](account-config-permissions.md)章节。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/bEsPoHo8RlSCqdMo64Rp6g/zh-cn_image_0000002838524607.png?HW-CC-KV=V1&HW-CC-Date=20261218T232828Z&HW-CC-Expire=31536000000&HW-CC-Sign=21C375CB2FF0C313A3DB97E85510FC2C82C9570578A28B81613095DDBF621AF5)
2. 权限申请通过后，您可通过修改应用工程 > app.json5中的versionCode触发权限生效。

   **图1** 修改前

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/bFxeQDOOQTu7OU3HPRDQog/zh-cn_image_0000002838484639.png?HW-CC-KV=V1&HW-CC-Date=20261218T232828Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F519AEDD35C0BBE2AFC99E224BEB17B511D94FE50701146CBD41343030FEEEE)

   **图2** 修改后

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/9Q5yB-OISTCemRguJlcHYw/zh-cn_image_0000002810364712.png?HW-CC-KV=V1&HW-CC-Date=20261218T232828Z&HW-CC-Expire=31536000000&HW-CC-Sign=1236766C4D55A2AE44BBCB996898F518013EF7307B3BFDB65E19F92664AD8BA9)
3. 确认是否需要使用获取风险等级能力，如需使用，请参考[获取风险等级](account-get-risklevel-introduction.md)申请对应权限。
