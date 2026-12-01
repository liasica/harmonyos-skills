---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-2
title: 1001502014 应用未申请scopes或permissions权限的可能原因和解决方法
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > Account Kit常见问题 > 1001502014 应用未申请scopes或permissions权限的可能原因和解决方法
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:26+08:00
doc_updated_at: 2026-07-03
content_hash: sha256:cdaf7b422b3378a4461799dbbb5714dbea9aaae8dd5638cb923e092524c67e83
---

**问题现象**

调用接口报错1001502014 应用未申请scopes或permissions权限。

**可能原因**

1. 没有申请对应的账号权限。
2. 权限申请成功后，最迟会在25小时后生效。
3. 使用[获取风险等级](account-get-risklevel-introduction.md)能力，但未申请获取风险等级权限。

**解决措施**

1. 申请对应权限，请见[申请账号权限](account-config-permissions.md)章节。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/Q_jTUkCiRPGhXoQBcnWKZA/zh-cn_image_0000002826512477.png?HW-CC-KV=V1&HW-CC-Date=20261201T092026Z&HW-CC-Expire=31536000000&HW-CC-Sign=896C9FD261DB08E910ADC7EF9E60AB8557026C30CE099909C456A1706CCA66AA)
2. 权限申请通过后，您可通过修改应用工程 > app.json5中的versionCode触发权限生效。

   **图1** 修改前

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/HIDwLanaT6uWrNRFcLvTDw/zh-cn_image_0000002797992552.png?HW-CC-KV=V1&HW-CC-Date=20261201T092026Z&HW-CC-Expire=31536000000&HW-CC-Sign=C23A78C653C496B185E00AAA60170BEBB55F18254DF5CAB12D05030530BB83F5)

   **图2** 修改后

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/gH-3amg9RnmI__tIbcWofQ/zh-cn_image_0000002826632419.png?HW-CC-KV=V1&HW-CC-Date=20261201T092026Z&HW-CC-Expire=31536000000&HW-CC-Sign=73951DD5694F0F2898C8727649346FB4D05E83BCA1756E5231155B734206A001)
3. 确认是否需要使用获取风险等级能力，如需使用，请参考[获取风险等级](account-get-risklevel-introduction.md)申请对应权限。
