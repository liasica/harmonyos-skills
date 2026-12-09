---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-2
title: 1001502014 应用未申请scopes或permissions权限的可能原因和解决方法
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > Account Kit常见问题 > 1001502014 应用未申请scopes或permissions权限的可能原因和解决方法
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:33+08:00
doc_updated_at: 2026-07-03
content_hash: sha256:14828c9e1362ae892a69dd7145ae8992aaf059747ff4b7bae671e6627429699a
---

**问题现象**

调用接口报错1001502014 应用未申请scopes或permissions权限。

**可能原因**

1. 没有申请对应的账号权限。
2. 权限申请成功后，最迟会在25小时后生效。
3. 使用[获取风险等级](account-get-risklevel-introduction.md)能力，但未申请获取风险等级权限。

**解决措施**

1. 申请对应权限，请见[申请账号权限](account-config-permissions.md)章节。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/KogpvaGoTaeTvTVSlHEe1Q/zh-cn_image_0000002829747765.png?HW-CC-KV=V1&HW-CC-Date=20261209T043833Z&HW-CC-Expire=31536000000&HW-CC-Sign=D316223EA7C338FEAB41773BF87FD69F493FAFF114EC86857165DEF4B16EEA40)
2. 权限申请通过后，您可通过修改应用工程 > app.json5中的versionCode触发权限生效。

   **图1** 修改前

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/beJseeAPQYmpm2OBQod2LQ/zh-cn_image_0000002801147970.png?HW-CC-KV=V1&HW-CC-Date=20261209T043833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C229A9DFDF2B633B93DA72F0110FFD7C59FEFEC46117349FA895350FBBDDB3B3)

   **图2** 修改后

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/a-bugoeET2Sm09Z5747ErQ/zh-cn_image_0000002829707825.png?HW-CC-KV=V1&HW-CC-Date=20261209T043833Z&HW-CC-Expire=31536000000&HW-CC-Sign=526EC7BC2BFDD8978A82C7BF27A452CDE604A941C575297BC027399154ED3768)
3. 确认是否需要使用获取风险等级能力，如需使用，请参考[获取风险等级](account-get-risklevel-introduction.md)申请对应权限。
