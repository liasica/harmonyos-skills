---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-faq-14
title: 如何解决证书链不完整？
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > IAP Kit常见问题 > 如何解决证书链不完整？
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:44+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:252a83333d85088c25af7086ed7505f4140c3ed1c941ffbbd64cdb003db00115
---

如果开发者提供的证书在IAP服务内置信任库中查询不到，则该证书不被IAP信任，需要构造完整的信任链以被IAP信任。

此处以Chrome浏览器最新版本（一般是支持自动验证证书链）为工具，以华为的证书为例，手工构造完整的证书链步骤如下：

**说明** 

开发者也可以选择其他证书链工具构造完整的证书链。

1. 查看服务器证书。

   访问[华为开发者网站](https://developer.huawei.com/consumer/cn/)，依次点击“查看网站信息 > 显示连接详情 > 显示证书 > 详细信息”，可查看证书状况，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/1WLO9fljTAaiBkwqE-OVhg/zh-cn_image_0000002801148186.png?HW-CC-KV=V1&HW-CC-Date=20261209T043844Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C8CF77E2714D797BE4E17C3994A5A363A1BFE059617E91496D3056327DBD55C)
2. 导出服务器证书链至文件中。

   依次点击“服务器证书 > 导出 > Base64 编码 ASCII，证书链（\*.pem;\*.crt） > 保存”，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/VABS8OdCTwG5hzteBejtrA/zh-cn_image_0000002829708039.png?HW-CC-KV=V1&HW-CC-Date=20261209T043844Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D41788AF194A4A8737BB8F106EB859A61BB7912CDBE1CD2796D3B1A5885B0DD)
3. 导出的证书链文件，使用文本编辑器打开.crt文件，可以看到与下图格式相似的PEM格式的证书内容，从上到下依次为“服务器证书 > 中间证书 > 根证书”，将已经拼接好的证书链返回给IAP服务器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/bDkGV6n4SleZ7SgAiZOulw/zh-cn_image_0000002829747983.png?HW-CC-KV=V1&HW-CC-Date=20261209T043844Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B08D816437A267CB18D60C468D0758884DE6B7E814071C0FA0215CDBC6EB46A)
