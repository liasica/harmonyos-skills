---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-faq-14
title: 如何解决证书链不完整？
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > IAP Kit常见问题 > 如何解决证书链不完整？
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:34+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:dcc8363c832df0bbe32783444dd72935793603e62bef66a8c61dca25d1c79df4
---

如果开发者提供的证书在IAP服务内置信任库中查询不到，则该证书不被IAP信任，需要构造完整的信任链以被IAP信任。

此处以Chrome浏览器最新版本（一般是支持自动验证证书链）为工具，以华为的证书为例，手工构造完整的证书链步骤如下：

**说明** 

开发者也可以选择其他证书链工具构造完整的证书链。

1. 查看服务器证书。

   访问[华为开发者网站](https://developer.huawei.com/consumer/cn/)，依次点击“查看网站信息 > 显示连接详情 > 显示证书 > 详细信息”，可查看证书状况，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/g4BG7QsvTNGgUPzIArBwhw/zh-cn_image_0000002840745917.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3AA03A0439FA62B01CB1427859AF014DDE9D059875862E4FE3DE8343596A42D)
2. 导出服务器证书链至文件中。

   依次点击“服务器证书 > 导出 > Base64 编码 ASCII，证书链（\*.pem;\*.crt） > 保存”，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/r9l69EAZRzyoiUUzCwTvxA/zh-cn_image_0000002840625927.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=247FB117842C1E5A2B268DD67CEC4C3100D3A4C07C3C55F6A19F90D784524B9F)
3. 导出的证书链文件，使用文本编辑器打开.crt文件，可以看到与下图格式相似的PEM格式的证书内容，从上到下依次为“服务器证书 > 中间证书 > 根证书”，将已经拼接好的证书链返回给IAP服务器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/xwhh0OI-QLiD_n_Jk0hQrw/zh-cn_image_0000002812586072.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=13CA69A2A12526CCCFC3C78EE3D1F8732F65F8A7D78F8B9EC30B00CD4A3359AB)
