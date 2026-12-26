---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-2
title: 1001502014 应用未申请scopes或permissions权限的可能原因和解决方法
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > Account Kit常见问题 > 1001502014 应用未申请scopes或permissions权限的可能原因和解决方法
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:49+08:00
doc_updated_at: 2026-07-03
content_hash: sha256:147e5b4e2a59e1cb94d598e3c51738a3d12d481d41f96ef3db438c768e211166
---

**问题现象**

调用接口报错1001502014 应用未申请scopes或permissions权限。

**可能原因**

1. 没有申请对应的账号权限。
2. 权限申请成功后，最迟会在25小时后生效。
3. 使用[获取风险等级](account-get-risklevel-introduction.md)能力，但未申请获取风险等级权限。

**解决措施**

1. 申请对应权限，请见[申请账号权限](account-config-permissions.md)章节。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/v9nfXmwhS2eSxuPM96gxZA/zh-cn_image_0000002843778599.png?HW-CC-KV=V1&HW-CC-Date=20261226T232849Z&HW-CC-Expire=31536000000&HW-CC-Sign=17EE11B3671A163B28453B1F4EB9A52F89B101057D0D8AB7199BECB9053F270A)
2. 权限申请通过后，您可通过修改应用工程 > app.json5中的versionCode触发权限生效。

   **图1** 修改前

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/qled5MQWSSOspiDT7IYH5A/zh-cn_image_0000002815578838.png?HW-CC-KV=V1&HW-CC-Date=20261226T232849Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD577D2D1EFDAA28140C712960E973519BF828A17362499ED6F00C3EE011355D)

   **图2** 修改后

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/62yQpeJPQrOOGC7M6m9S5A/zh-cn_image_0000002843858581.png?HW-CC-KV=V1&HW-CC-Date=20261226T232849Z&HW-CC-Expire=31536000000&HW-CC-Sign=47D7428B83DA7F7947AC4DD7939C613CDE2B06EBFB6D474DB7B61472DDDA87BD)
3. 确认是否需要使用获取风险等级能力，如需使用，请参考[获取风险等级](account-get-risklevel-introduction.md)申请对应权限。
