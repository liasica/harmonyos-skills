---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-generalcard-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 通用凭证 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:12+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:37ae4a2b28c9d8ffb3222e57ef1316c4e9dced6ce3f88737f391c1edc9555082
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/0KoSa6bBRvySXArIRfUkCQ/zh-cn_image_0000002843859067.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D89BB60333AE029BED0F4414A321364A9A7C556E6EA96C06CF1CA06AD3DB579)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/ktvdY-60T7q_Q37YkDy3WQ/zh-cn_image_0000002843779087.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=53ECC82C4F8B44F96ABE369D40A5A704EBDDFA39F58B511216D1F78E93DE6239)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/MwQA2NglTwCCE7Iy5ItAYA/zh-cn_image_0000002843779089.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=A001131BDBB4023BB0B591B07E29474FAF63523ED337D85FBDB6BF8931809E6B)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/TOyc5LGOSPS3gKmzgaJwqQ/zh-cn_image_0000002815739298.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD8AB059FB8F68B9CF54F302F3CBC5D89D8B4DD89DA46CF71026883A053CEC30)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/-styhDIORvqsB3i1YnrTjw/zh-cn_image_0000002843779099.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=66ACF2641C98F34453C56843EB07073F87E074C09DDEAEEEC963BFFE819DDA2D)
5. 配置Wallet Kit服务参数：服务类型选择票，服务子类型选择通用凭证，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/ODHMPpLDRmOeMxx-q8BJpg/zh-cn_image_0000002815739308.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=B05E263B6EA238243C4869B768C1393FF4B663D46D805AA344C4DAC756ED103A)

   | **参数** | **说明** |
   | --- | --- |
   | 服务名称 | Wallet Kit首页列表展示该开发者所有创建的服务时，服务名称用于区分不同的服务。建议命名为公司简称+Wallet Kit+应用场景，长度不超过64个字符。 |
   | 服务类型 | 固定选择“票”。 |
   | 服务子类型 | 固定选择“通用凭证”。 |
   | 服务项目 | 选择接入的服务项目。 |
   | 默认卡名称 | 在钱包内显示的默认卡名称，长度不超过64个字符。 |
   | 服务号 | 开发者服务号，用于区分不同的项目和服务。建议格式为【hwpass.公司简称.项目名称.pass.服务项目】，须以hwpass开头 (自动填充，无需输入)，可为数字、字母，长度不超过32个字符。 |
   | 服务公钥 | Wallet Kit服务器认证开发者身份的凭证。依据页面上的"公钥操作步骤指导说明"生成公钥并回填。 |
   | 服务器地址前缀 | 开发者服务器地址，用于Wallet Kit服务器在开卡或删卡成功后回调开发者。如果不需要回调结果，可以不填该字段。 |
6. 配置NFC&二维码参数：按需选择卡片激活设备限制，可展码通行，但不涉及NFC，默认在用户华为账号登录的所有设备可见，不支持动态二维码，推荐配置如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/z1g_dc7ITGmAadtpBJl1tQ/zh-cn_image_0000002815739338.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AB5E6CD58A63CEDC3C236D313ADE791267B3FC33B1B9A050E291EFC47A65FF9)
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/Z9JeoPZpT0i11-7UwaypwA/zh-cn_image_0000002815579368.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EBF7FB014950C36C224EAD182692B1984C0AAA27F36BF3AE56E9964F6C32CC7)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   基本信息配置：可指定背景色、字体颜色、LOGO等，并输入样例信息查看实际通用凭证的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/Uq13927VRTiT2MhB-O9pTA/zh-cn_image_0000002843859111.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=401BC37B3E83A9B557BA5FB7B6750EE7BDD4487876E59A9AEA5C0D1034E36BFB)

   主要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/giE4hPLWRt-Iq07QLK2VVw/zh-cn_image_0000002843779123.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=9ABE7F719E7277ACDDA01A46273E7B3DB8B0E83285385F667D47D2D3928A93A2)

   次要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/OCExyTL1TauNaHbaGZCqzA/zh-cn_image_0000002815739332.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EB5A4F019781612EB9F4D9A34653B83BB4848353FA59375CBF7AD563E1EF31E)

   功能区配置：支持卡片信息和删除功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/Ty0U8tCURCqGV0XLvxbGRw/zh-cn_image_0000002843859105.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C715947A29A6812030C21306325CB5EE0C1FAB253BAF5CB20539E7A6EA6649F)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 用于控制钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/-m5xWxVZQt2WCans-YCqpA/zh-cn_image_0000002843779125.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C4F6C9307F93EA754654C24ECBF066B8DED94CA789103848B204CD2620EA260)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/MqToENT8SuSWCKx0KrYd7A/zh-cn_image_0000002815739334.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=618AD79509E55FD37DF931F2C26585A0437B148D3E69B38C3EF9B83F21DD4690)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成通用凭证Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/8IIzxImTTiSgO4zNIhpLEg/zh-cn_image_0000002843779103.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE2BB76D9C8AECFC42A819A39E2B0163C6FE10F7D8CACC9C30BCCEA0589F0DEA)
