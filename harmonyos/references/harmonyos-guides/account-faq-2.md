---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-2
title: 1001502014 应用未申请scopes或permissions权限的可能原因和解决方法
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > Account Kit常见问题 > 1001502014 应用未申请scopes或permissions权限的可能原因和解决方法
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:02+08:00
doc_updated_at: 2026-07-03
content_hash: sha256:439ba2a8cf637617da21604bb1728811cb00713c9c182f1db693c64625a5d2bc
---

**问题现象**

调用接口报错1001502014 应用未申请scopes或permissions权限。

**可能原因**

1. 没有申请对应的账号权限。
2. 权限申请成功后，最迟会在25小时后生效。
3. 使用[获取风险等级](account-get-risklevel-introduction.md)能力，但未申请获取风险等级权限。

**解决措施**

1. 申请对应权限，请见[申请账号权限](account-config-permissions.md)章节。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/sw-XE0cGQ_Wy6FeJMXwzLQ/zh-cn_image_0000002805986240.png?HW-CC-KV=V1&HW-CC-Date=20261215T145802Z&HW-CC-Expire=31536000000&HW-CC-Sign=E61098A26E6416BB1290131B4AB073EE2C53247C1DBC01E37785FFCE6139DAFC)
2. 权限申请通过后，您可通过修改应用工程 > app.json5中的versionCode触发权限生效。

   **图1** 修改前

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/l6VE664tROifVqEOnCqvUQ/zh-cn_image_0000002806146170.png?HW-CC-KV=V1&HW-CC-Date=20261215T145802Z&HW-CC-Expire=31536000000&HW-CC-Sign=848FC8878BEA753027B0C2BD4D5E5E1E2CE361BEEA960B1126711A38BA3A6436)

   **图2** 修改后

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/t1_MnW8pQ7CY3v2PjRcw3g/zh-cn_image_0000002834385929.png?HW-CC-KV=V1&HW-CC-Date=20261215T145802Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7BE9F452DCFB471F236FF233E7ED4BEEA2FE0988B3E6E6CAC1E4DB3BAA1B72A)
3. 确认是否需要使用获取风险等级能力，如需使用，请参考[获取风险等级](account-get-risklevel-introduction.md)申请对应权限。
