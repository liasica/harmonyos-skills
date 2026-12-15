---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-ticket-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 活动/景点门票 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:24+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:c0e1950c89dd5f462fb819f3f305c77c511390a6a0e298bd018f03e9c3cf8e55
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/pB5Gs60XRH6e5_f-io0mnw/zh-cn_image_0000002834466411.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DCD4631EC12F08AFFAF1AB28ECA99F5FE61B72A6C110B64424D1866CCB953C5)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/OXzqyxS4TXirxWU-pv840A/zh-cn_image_0000002806146658.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFD1F4AD28670FFFD98F3B28634E6122025BF764B1B6FE47D6368EBB0452E105)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/bihWUJtNRsynf6NKyghCBw/zh-cn_image_0000002806146660.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=F41D2B93715AC59D145502F57D788CD32080D9935D5C34C02C93895AF4BCFF08)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/tBauBtSSQIeGBbsEDs2VkQ/zh-cn_image_0000002834386421.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=073EF087643C38C3678D753E4073D5A13B8AB1FEC738DB9F3B4C72E222B7FFE5)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/-B-UCcHqSLidA8lXUyH6IQ/zh-cn_image_0000002806146670.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF564D91F85AA221E64F6EB323C5068C1D76B12F4ADBD7A6FEE99E930F516283)
5. 配置Wallet Kit服务参数：服务类型选择票，服务子类型选择门票，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/rVhFc98qT5qVIVRHpZit7w/zh-cn_image_0000002834386431.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CB39627C35DEB568A8C46A21A7F73AE2D08969FEB3D438930EA1FD04B7368F3)

   | **参数** | **说明** |
   | --- | --- |
   | 服务名称 | Wallet Kit首页列表展示该开发者所有创建的服务时，服务名称用于区分不同的服务。建议命名为公司简称+Wallet Kit+应用场景，长度不超过64个字符。 |
   | 服务类型 | 固定选择“票”。 |
   | 服务子类型 | 固定选择“门票”。 |
   | 服务项目 | 选择接入的服务项目。 |
   | 默认卡名称 | 在钱包内显示的默认卡名称 ，长度不超过64个字符。 |
   | 服务号 | 开发者服务号，用于区分不同的项目和服务。建议格式为【hwpass.公司简称.项目名称.pass.服务项目】，须以hwpass开头 (自动填充，无需输入)，可为数字、字母，长度不超过32个字符。 |
   | 服务公钥 | Wallet Kit服务器认证开发者身份的凭证。依据页面上的"公钥操作步骤指导说明"生成公钥并回填。 |
   | 服务器地址前缀 | 开发者服务器地址，用于Wallet Kit服务器在开卡或删卡成功后回调开发者。如果不需要回调结果，可以不填该字段。 |
6. 配置NFC&二维码参数：可展码通行，但不涉及NFC，默认在用户华为账号登录的所有设备可见，不支持动态二维码，推荐配置如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/1SjhI7rKQkOinrtJL1qSJQ/zh-cn_image_0000002806146698.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD686C7D60EC6CEB4DBDF88668E8219EB00CDD6D2D5F3F99999ECC44D3B4B38A)
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/Yg_rlV3oShOUB_hm62Xjeg/zh-cn_image_0000002834386461.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=B22C47F4ECFF0C913B8C942F01F1E98C7339653FF9BE98C14052104A7A3B5FEA)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   基本信息配置：可指定背景色、字体颜色、LOGO等，并输入样例信息查看实际活动/景点门票的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/jAx_-auOQGSDoNoR-Ruw8A/zh-cn_image_0000002805986770.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=889AB1618FFC277E5EC443C886932173F1CAFD38B351F39E8BE442F6A40BAD23)

   主要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/bFUxo2YiRFypoR83pi6KQw/zh-cn_image_0000002806146694.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2B7A93A9479AF8354922B854E0AA5C484CF2C0B66D8C25CABEC06C798EE55DC)

   次要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/TIbNo0cRQqiPt3o66VQiXw/zh-cn_image_0000002834386455.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=2703B353F5FB36E59B8EB83F72FCBF707C1751D9BBB703E742FA0A295B5BA85D)

   功能区配置：支持卡片信息和删除功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/fDDYwF7bSdG0EnpFmQGW6w/zh-cn_image_0000002834466449.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=90411B11D9D1A5F5511126583BCA218A5C5CC38D43C38B63A949982BD4412A31)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 用于控制钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/LCrc7hmKTmWIDQmgGkWjzw/zh-cn_image_0000002806146696.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=08EA9E70CEFAC59C8DE74BDC7D099D29D134D74907F1BF2C6A4B046F3E253845)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/hg1dWQC0RRWzdOEYsggJEQ/zh-cn_image_0000002834386459.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=65A19F189080C7D878DB0BF4005EFEF4D9CA40B53FAE1BEBEAA866C293D0EC0F)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成活动/景点门票Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/W5-UI2zbTEOYa_HtinTcyw/zh-cn_image_0000002806146674.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2CD32FE7D20C3CDF162ADCE18E1F57EB77377BAFF16FAA23A76C4764D07093D)
