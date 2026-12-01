---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-faq-14
title: 如何解决证书链不完整？
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > IAP Kit常见问题 > 如何解决证书链不完整？
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:39+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:0184eb165d2eacbc4db41b5b455615d01fa068cd7529d65a33c41f2c7173e885
---

如果开发者提供的证书在IAP服务内置信任库中查询不到，则该证书不被IAP信任，需要构造完整的信任链以被IAP信任。

此处以Chrome浏览器最新版本（一般是支持自动验证证书链）为工具，以华为的证书为例，手工构造完整的证书链步骤如下：

**说明** 

开发者也可以选择其他证书链工具构造完整的证书链。

1. 查看服务器证书。

   访问[华为开发者网站](https://developer.huawei.com/consumer/cn/)，依次点击“查看网站信息 > 显示连接详情 > 显示证书 > 详细信息”，可查看证书状况，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/7vbfyq6GRNKKfwe7XHW53A/zh-cn_image_0000002797992768.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE6661A3C42BAB1ED18753837AA148BC8CDB5C7643D2607B2EE87086FCC7AF78)
2. 导出服务器证书链至文件中。

   依次点击“服务器证书 > 导出 > Base64 编码 ASCII，证书链（\*.pem;\*.crt） > 保存”，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/1O5sT5NXSZuqg5wFYOxfsA/zh-cn_image_0000002826632635.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABFA6E54CCF525F7B2B9850978A1B69251F416B6D3023422CE1F318C6710D40A)
3. 导出的证书链文件，使用文本编辑器打开.crt文件，可以看到与下图格式相似的PEM格式的证书内容，从上到下依次为“服务器证书 > 中间证书 > 根证书”，将已经拼接好的证书链返回给IAP服务器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/QRvybtbfQQK0BZkaYQsavg/zh-cn_image_0000002826512693.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCEEE33422364DBF0AF1C1CDABC0DA627459510A9137899D1B97605C6FCA592E)
