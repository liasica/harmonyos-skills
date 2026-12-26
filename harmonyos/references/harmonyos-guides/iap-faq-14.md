---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-faq-14
title: 如何解决证书链不完整？
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > IAP Kit常见问题 > 如何解决证书链不完整？
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:00+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:bd177ac8a51098ace75f3959a71a3b233d73c9af05b2514422df6f653ebe369e
---

如果开发者提供的证书在IAP服务内置信任库中查询不到，则该证书不被IAP信任，需要构造完整的信任链以被IAP信任。

此处以Chrome浏览器最新版本（一般是支持自动验证证书链）为工具，以华为的证书为例，手工构造完整的证书链步骤如下：

**说明** 

开发者也可以选择其他证书链工具构造完整的证书链。

1. 查看服务器证书。

   访问[华为开发者网站](https://developer.huawei.com/consumer/cn/)，依次点击“查看网站信息 > 显示连接详情 > 显示证书 > 详细信息”，可查看证书状况，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/A95UqZLjSy-Nz56_8vzHcw/zh-cn_image_0000002815579052.png?HW-CC-KV=V1&HW-CC-Date=20261226T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBC09E7202E6130016C29D312BB0E8081B2941EC011CD5B312925FF732E45AAD)
2. 导出服务器证书链至文件中。

   依次点击“服务器证书 > 导出 > Base64 编码 ASCII，证书链（\*.pem;\*.crt） > 保存”，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/sg68L5ChQw2xSQ-f6-RtAA/zh-cn_image_0000002843858795.png?HW-CC-KV=V1&HW-CC-Date=20261226T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=074AC39A50D35B3781AEA9B9E38CF942691421A375CC3B28B1EDD373478A0682)
3. 导出的证书链文件，使用文本编辑器打开.crt文件，可以看到与下图格式相似的PEM格式的证书内容，从上到下依次为“服务器证书 > 中间证书 > 根证书”，将已经拼接好的证书链返回给IAP服务器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/dLcZp7ZPS9KrxoumPZsXMA/zh-cn_image_0000002843778815.png?HW-CC-KV=V1&HW-CC-Date=20261226T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=73B8E8A9C0AB49B5830B7545C762D02F2BE3A103D98CCF84D212D2E0309C2128)
