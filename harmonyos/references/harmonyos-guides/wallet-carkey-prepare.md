---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-carkey-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 数字车钥匙 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:23+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:cd18b49d208bbfcabdcec7fee329df113b3d3c7a146268b12db7145b41c11c14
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/2tqEUO_XTzaO7eACsVRUMA/zh-cn_image_0000002834466411.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=376054A113FF6922996CA71508900BECCCB4F8F1140969FDD3E0EF6AA941C664)
2. 选择车主App所在的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/s-1j1O7VR7ax1A3NF7V_6A/zh-cn_image_0000002806146658.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B350EDA5F1FEC303DA52856D1ED22F393C3AF2886AF1CE80A01A86BD3A3596C)
3. 选择车主App对应的HarmonyOS应用，将会展示如下应用信息，其中Client ID和Client Secret会用于DK服务器向华为钱包服务器发起https请求时[获取AccessToken](../harmonyos-references/wallet-rest-api-public.md#获取accesstoken)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/KFiwnuYQQ2i7B3hFja431w/zh-cn_image_0000002834386419.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=04575B713125BFFCCA111DEA0EFE557999B72FEDF547BB7BBA53BCFD1D556F5B)
4. 选择“开放能力管理”，找到“华为钱包”，勾选并保存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/V58uu-FCRj6NWxN7gw1V1g/zh-cn_image_0000002805986730.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEBD7041C7D7EA998D19B3AC3CAFEB24916C8725F625935D0766746374E450CE)
5. 在车主App应用界面左侧的功能菜单中选择“钱包服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/LjkisOSRSkWUiF2BUiG5HA/zh-cn_image_0000002834466413.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=37C792CD3FE3499FFAA47457C89AA079D488DA1C444678EC01127CB056131E46)
6. 点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/QJnqnET_RZ-Eqt6WAEDWUg/zh-cn_image_0000002806146660.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB61D347F5EC8D1D256C4BEB28FBEBCB9EA6DF83DC61D70F040858F43B2DE5C5)
7. 选择“产品接入华为钱包服务”，然后点击“点击申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/jRvWX8P_T8206LnI-YAkdw/zh-cn_image_0000002834386421.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C257EEE417FB4B4942E67E2EC65D45069FDFB4C90F26FDDDCF7CD6306CE5415)
8. 选择接入版本，点击“老版本”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/t1nQMQICRD-fVixHzYmv9g/zh-cn_image_0000002805986732.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B3A301028BB2AD095289FD42CBC10A01075D7B1C4976733A726BF7D4D320D6E)
9. 配置Wallet Kit服务参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/tvmsd7ulSdOki6Aa9-N6zA/zh-cn_image_0000002834466415.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=68AAD1C9ED46D22521C82C96EDA6B5C010A6664DBEAEF4F6124DBAD04B9830B9)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/ZCT_lYJnQ_O1zi4cNA2JZA/zh-cn_image_0000002806146662.png?HW-CC-KV=V1&HW-CC-Date=20261215T145822Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DFB708333316F7FECF0E144FEDEA75E37935A6E6AA6F2C9DD7850B4B099CA1F)

| **参数** | **说明** |
| --- | --- |
| 是否支持跨设备移动同步 | 固定选择“是”。 |
| 是否开通NFC能力 | 固定选择“是”。 |
