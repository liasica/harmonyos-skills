---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-carkey-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 数字车钥匙 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:51+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:8fa14ed48a81f59d612a6cc4092c4e52ac2cc5ba04cff65e68dd26dd4e63175a
---

## 准备图片素材

| 项目 | 尺寸规范 | 示例 |
| --- | --- | --- |
| 卡面logo | 128×128px，背景要求透明，底图要求128px直径白色圆形，logo居于中心位置。 |  |
| 卡面背景 | 1312×820px，方形直角，请勿切圆角，图片的边框不要有白边。 | 见卡面logo的示例 |
| 卡面（logo+背景） | 将卡面logo和卡面背景按照示例进行组合。1312×820px，方形直角，请勿切圆角，图片的边框不要有白边；logo居于背景左上角，与背景左边和上边间距均为96px。 | 见卡面logo的示例 |
| 添加入口 | 尺寸要求256×256px，背景要求白色，方形直角，请勿切圆角，logo居于中心位置。 |  |
| 车主App logo | 特殊情况下（比如春节等节日、重大宣传目的等）车主App logo会附加宣传元素，请提供不附带宣传元素的原始的logo图片。 |  |

## 准备配置和联调信息

下载并填写[准备配置和联调信息checklist](https://gitcode.com/HarmonyOS_Samples/wallet-kit-for-harmony-os_demo)。

## 创建Wallet Kit服务

在创建Wallet Kit服务前，需要先创建企业项目与应用，参考[应用开发准备](application-dev-overview.md)完成基本准备工作和指纹配置。

如果已经在HarmonyOS 5.0之前版本接入过ICCE车钥匙，可以跳过当前部分，直接复用已有的Wallet Kit服务。

1. 登录[AGC](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/N8p8KtcrSbi9iF47ihlvjQ/zh-cn_image_0000002798152968.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F38EF08132859FFFBA5320E9F3A3DD506F4C38C2C0424D42A11DB56BEE15325)
2. 选择车主App所在的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/Fjq4QvU2Q76cnqfY8qmpNA/zh-cn_image_0000002797993040.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AB29060E44838674F4BC4DF8DC3C5BC99A4EEF525DA5DFDB768DA5A1A82CD35)
3. 选择车主App对应的HarmonyOS应用，将会展示如下应用信息，其中Client ID和Client Secret会用于DK服务器向华为钱包服务器发起https请求时[获取AccessToken](../harmonyos-references/wallet-rest-api-public.md#获取accesstoken)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/Ve7ClzsdRe6v17ZtNJ5VIQ/zh-cn_image_0000002826632907.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=F010E54085C8FF2E8C0B1E98A9341552B46DB99E1BCF179FDB949D10BBEC547D)
4. 选择“开放能力管理”，找到“华为钱包”，勾选并保存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/Bx4aDaNrQ_G-nGKF3ABngQ/zh-cn_image_0000002826512965.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A1B2898B34BDB3BF8A3FF100E4283445195E11A1C873790991880B55751603B)
5. 在车主App应用界面左侧的功能菜单中选择“钱包服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/lgr4kdZvTtKQK9NDIbEYTg/zh-cn_image_0000002798152970.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB2F6C97D3A3920FF805FA5E5502D92EF2679290F69B64F0BFD3FC64E3A5B9B6)
6. 点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/YRrIwlzBS5-50QbFaTjMoQ/zh-cn_image_0000002797993042.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=048DEEE7D3DD39DDE4B302B6C818107F5842B6573B882AD12AAAD083BBEC3D99)
7. 选择“产品接入华为钱包服务”，然后点击“点击申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/k2bIreNPS_iFoT1DWfXBWA/zh-cn_image_0000002826632909.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=56F10F94239EA68FB8D723D1CDE7DF20A7822322E86B4DF46C31A61E09A76884)
8. 选择接入版本，点击“老版本”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/3lFbCHybSGi5gHgbWiVqEw/zh-cn_image_0000002826512969.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D717B41BDC872B006B4B59204CC83682DF8C785901AE9881BDE0B4A907E40ED)
9. 配置Wallet Kit服务参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/BhBIdR_1Rki5JWCP18ecbw/zh-cn_image_0000002798152972.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3C43E65E96A686ACB646E59820FDC1BB23F8BDC3B3D1DF3BB5E78D741B70A98)

   | **参数** | **说明** |
   | --- | --- |
   | 服务类型 | 固定选择“钥匙”。 |
   | 服务项目 | 固定选择“ICCE车钥匙”。 |
   | 服务名称 | 建议使用品牌+车钥匙+环境名称，例如：  XX车钥匙-生产环境  XX车钥匙-测试环境  该字段仅用于方便开发者区分自己配置的多个服务。 |
   | 服务号 | 该字段为ICCE车钥匙卡片的发卡机构标识，用于唯一标识发卡机构，钱包可根据此值进行发卡机构的管控。 |
   | 接入方式 | 固定选择“云端接入”。 |
   | 回调地址 | 参见[准备配置和联调信息](wallet-carkey-prepare.md#准备配置和联调信息)中的“spNfcOperCallBackUrl”。 |
   | 用户公钥 | 按照“公钥操作步骤指导说明”提供的第一种方式：“网页、短信、Email、App应用内方式生成安全密钥”，使用该方式生成的公钥，并妥善保存公钥和私钥。 |
10. 配置NFC参数后，点击“下一步”，最终完成创建。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/tnqOaMlQQQKcIlh7qEmjlA/zh-cn_image_0000002797993044.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=294AF33D83095AD37B932F1201A6EB9162D911DF759C7CCDE13A53D4657653F4)

| **参数** | **说明** |
| --- | --- |
| 是否支持跨设备移动同步 | 固定选择“是”。 |
| 是否开通NFC能力 | 固定选择“是”。 |
