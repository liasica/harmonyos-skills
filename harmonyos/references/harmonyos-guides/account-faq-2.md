---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-2
title: 1001502014 应用未申请scopes或permissions权限的可能原因和解决方法
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > Account Kit常见问题 > 1001502014 应用未申请scopes或permissions权限的可能原因和解决方法
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:23+08:00
doc_updated_at: 2026-07-03
content_hash: sha256:314de9b045fccdadef5915939845dc1f4f2054f41416db7f529534b6355be659
---

**问题现象**

调用接口报错1001502014 应用未申请scopes或permissions权限。

**可能原因**

1. 没有申请对应的账号权限。
2. 权限申请成功后，最迟会在25小时后生效。
3. 使用[获取风险等级](account-get-risklevel-introduction.md)能力，但未申请获取风险等级权限。

**解决措施**

1. 申请对应权限，请见[申请账号权限](account-config-permissions.md)章节。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/eHNUMLfISO2OZw5YAAnXZA/zh-cn_image_0000002812585854.png?HW-CC-KV=V1&HW-CC-Date=20261225T000023Z&HW-CC-Expire=31536000000&HW-CC-Sign=A25202934CD5B400A82FB0196BFFF5AC4DFC191DDA7BC7BF8BDC8FF7317A840B)
2. 权限申请通过后，您可通过修改应用工程 > app.json5中的versionCode触发权限生效。

   **图1** 修改前

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/A3pkpKtaTMmCtejhF6K6hg/zh-cn_image_0000002840745701.png?HW-CC-KV=V1&HW-CC-Date=20261225T000023Z&HW-CC-Expire=31536000000&HW-CC-Sign=67A919ADADF1EDC2368AF892C0516C6E70BC8DE3FD30710912EFF63C63B7F30E)

   **图2** 修改后

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/1xjL3u54QXmWWT1fPSvwHg/zh-cn_image_0000002840625713.png?HW-CC-KV=V1&HW-CC-Date=20261225T000023Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1497A05D787B8D372B177136F51A701FD7170C74B0DED9DC048B31A3249782B)
3. 确认是否需要使用获取风险等级能力，如需使用，请参考[获取风险等级](account-get-risklevel-introduction.md)申请对应权限。
