---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-travel-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 出行凭证 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:11+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:85be4577debbcac5ce713f56fca96453c431dbd0247e995144b10f47ffa5c76b
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/IfMMPx0NTX2tThJKpIRY3A/zh-cn_image_0000002843859067.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E56854C9320B838A304FD964C3B2703676FD90011021CA7548AA1FAE80FE7D8)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Qi64gw-FTvaoxwFWCIGO9g/zh-cn_image_0000002843779087.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=A04C02A319EC91AF0F12BB120B04A16FFC4DB468C60480337C26A4B53EE755DE)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/0qYqqsH1TMya8sE16QY8RA/zh-cn_image_0000002843779089.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2C8F3D6C68D8D2E33BEDE66C3CF57F2AC6D85E96426AD33071F2C786B6D56ED)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/VxUgJi4iR2Ss5k7BwVALPA/zh-cn_image_0000002815739298.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=27473A20727C1E976E7B42B56F623D143242E2BFBB4582FF069B55D6189B6FD9)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/TYbEGOkATcWZbzG-8cMdAQ/zh-cn_image_0000002843779099.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B7B5AAC97C7A1F9A6561848AE94C7D2AF7385B661ABF70B57139D24F637458E)
5. 配置Wallet Kit服务参数：服务类型选择票，服务子类型选择出行凭证，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/VgnOUa74SH6NeZ5vcBWTNQ/zh-cn_image_0000002815739308.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9E20F1F26397A82162C215BCA821D1B33A5813DE52DF40040AD7DFD02C37EB5)

   | **参数** | **说明** |
   | --- | --- |
   | 服务名称 | Wallet Kit首页列表展示该开发者所有创建的服务时，服务名称用于区分不同的服务。建议命名为公司简称+Wallet Kit+应用场景，长度不超过64个字符。 |
   | 服务类型 | 固定选择“票”。 |
   | 服务子类型 | 固定选择“出行凭证”。 |
   | 服务项目 | 选择接入的服务项目。 |
   | 默认卡名称 | 在钱包内显示的默认卡名称 ，长度不超过64个字符。 |
   | 服务号 | 开发者服务号，用于区分不同的项目和服务。建议格式为【hwpass.公司简称.项目名称.pass.服务项目】，须以hwpass开头 (自动填充，无需输入)，可为数字、字母，长度不超过32个字符。 |
   | 服务公钥 | Wallet Kit服务器认证开发者身份的凭证。依据页面上的"公钥操作步骤指导说明"生成公钥并回填。 |
   | 服务器地址前缀 | 开发者服务器地址，用于Wallet Kit服务器在开卡或删卡成功后回调开发者。如果不需要回调结果，可以不填该字段。 |
6. 配置NFC&二维码参数：可展码通行，但不涉及NFC，默认在用户华为账号登录的所有设备可见，不支持动态二维码，推荐配置如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/paHBnEzQRTeLrrD1a2bNfA/zh-cn_image_0000002815739330.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=80E7C58715EB135A21E3F7ED28EA0B328459C03C5C665E03C8B2564A71A7D9E5)
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/ea8dK4NuRPW9ysXqpejCZg/zh-cn_image_0000002815579360.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=51D69C1F7F0BB92C5CFEEBEEF9F898578501CBDFE04DC26822C028854D5C89B5)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   基本信息配置：可指定背景色、字体颜色、LOGO等，并输入样例信息查看实际出行凭证的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/Ji-w81H0SaWEbvAc5ioSmA/zh-cn_image_0000002843859103.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=5914BF2A8CB3C404CDDED23505DE9AC174FA8826EAC58A5455669DF29286DC28)

   主要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/r4XG41hjQxyopNYzD4yY1Q/zh-cn_image_0000002843779123.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9DCE4AAA681604B5B84BCFCCE47B5E57E2C5706E051E302802EA710F1FA6C72)

   次要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/7FadEnGcSbqTC1FNNGvbvw/zh-cn_image_0000002815739332.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E1619D17C685E59D1D8D33D3BFCD963EE0F3C2B3EA019A3ACDFB8A82DD9FAFE)

   补充信息区配置：该区域不展示标签，仅展示内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/M_KfvF8iQU2kEquQuEFwWg/zh-cn_image_0000002815579362.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=E06ED9C6AAA2F90470D19A5E86A34BED41F8B298EC41ABB1E2967A87CE6E6D4A)

   功能区配置：支持卡片信息和删除功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/JTbe9n2yRFuNPFhzVzCZzg/zh-cn_image_0000002843859105.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEF13D368B17359FF6FFF39B97AD5B4383F95F6E35E87E0455491F70FFC9EAC8)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 用于控制钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/X0aVn6wKT_yWx0N5Vtep8g/zh-cn_image_0000002843779125.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=5022DE8A8CD8ABCCE3AC7196E136CF2BF1E6620720BF31AA529466FF3AE29379)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/-L2gzebbRp-CHRsj1weRdg/zh-cn_image_0000002815739334.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=D93F88769A736F95D7B79C5691D785900738B53F9810D68AE38E2EEFF4BBD776)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成出行凭证Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/Cr8k-VEQQ12kL493WIgBvA/zh-cn_image_0000002843779103.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=530A90CD1047275439E58A0D8F42FF42A6FD3442FC544EDE6ADC347797CC37E5)
