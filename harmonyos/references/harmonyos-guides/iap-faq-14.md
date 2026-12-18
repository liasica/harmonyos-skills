---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-faq-14
title: 如何解决证书链不完整？
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > IAP Kit常见问题 > 如何解决证书链不完整？
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:41+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:d9be8aa31e55361ef7857fe38eadbe9ec7c09ddfb861ca40c249369330db9d24
---

如果开发者提供的证书在IAP服务内置信任库中查询不到，则该证书不被IAP信任，需要构造完整的信任链以被IAP信任。

此处以Chrome浏览器最新版本（一般是支持自动验证证书链）为工具，以华为的证书为例，手工构造完整的证书链步骤如下：

**说明** 

开发者也可以选择其他证书链工具构造完整的证书链。

1. 查看服务器证书。

   访问[华为开发者网站](https://developer.huawei.com/consumer/cn/)，依次点击“查看网站信息 > 显示连接详情 > 显示证书 > 详细信息”，可查看证书状况，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/NPpyD5-dSdC45MYsIJ5DgQ/zh-cn_image_0000002838484853.png?HW-CC-KV=V1&HW-CC-Date=20261218T232841Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9097D355C09C129FE26890E7E0E993A79D5CE8E883E38BD3159035795C43F03)
2. 导出服务器证书链至文件中。

   依次点击“服务器证书 > 导出 > Base64 编码 ASCII，证书链（\*.pem;\*.crt） > 保存”，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/UxfARvZGRq6uMp_XaUykVg/zh-cn_image_0000002810364926.png?HW-CC-KV=V1&HW-CC-Date=20261218T232841Z&HW-CC-Expire=31536000000&HW-CC-Sign=17E4509C7FFCFE154B83DC3ED3D64D0373CF3B0F3F7A50C654D20FD537A45A29)
3. 导出的证书链文件，使用文本编辑器打开.crt文件，可以看到与下图格式相似的PEM格式的证书内容，从上到下依次为“服务器证书 > 中间证书 > 根证书”，将已经拼接好的证书链返回给IAP服务器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/89MDAwz6Q4SQXz2gmT8Wxw/zh-cn_image_0000002838524825.png?HW-CC-KV=V1&HW-CC-Date=20261218T232841Z&HW-CC-Expire=31536000000&HW-CC-Sign=F28AD5165FF18C8613963578A55A20A84BBEBAE9C57696A89017777FDF5C22F2)
