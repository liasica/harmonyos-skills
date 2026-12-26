---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-ticket-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 活动/景点门票 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:12+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:72eea3f2dabef9d15280ad1cd53f8a13f1aa21f547b8aa19229c7f972c7697b8
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/uvw7nVJZSx2QgbCavjQEyA/zh-cn_image_0000002843859067.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BFB3113800C84BE9BA1755BEF2F84DA6885FF4040CB7571E9AE3E2B09D2068C)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/Se1Fkr2NSZCg10x0mqzjkA/zh-cn_image_0000002843779087.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EE25D2F32E7B5A2305C06EF0BF44C9DC5BCCDF44CC7932861033E2D71BFEA86)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/mnuyO5DTQR-zslmblshguA/zh-cn_image_0000002843779089.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC5C97E23E92D4A73A641515A88068CA443D3657A5498A94657850CECABB4569)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/z6CVwTyNQ7a7MXTkgpiRpA/zh-cn_image_0000002815739298.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=17B185875438BD30F0E65FA245D30238523A0C6B4EAF50504FE124EF4096CC64)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/Be__OapkRtqg-r3Oqbfl3w/zh-cn_image_0000002843779099.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=379E03DC1840A13FC5C72E828612378084C2F4B4615C9F1C4A275FFF26AF18CB)
5. 配置Wallet Kit服务参数：服务类型选择票，服务子类型选择门票，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/f-tGF-jlTPWtI9Cg49j8gg/zh-cn_image_0000002815739308.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=0928C65820095BE9337961933886203A6A121B9DFDBBBD72F8E81421A7598CA0)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/WFxLLh5-QGW8nmGepLtoiQ/zh-cn_image_0000002843779127.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=37F67F1E98E41608A21FEDA677E73AFE4EB103752DFD07DA429E5AAC47F006FF)
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/wPKBzRCwSSyhsTGaezKDHw/zh-cn_image_0000002815739336.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=A867BCC7C50E06FF92572D35A2FFF4261A3190334B280967B1A0389B1A3722DA)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   基本信息配置：可指定背景色、字体颜色、LOGO等，并输入样例信息查看实际活动/景点门票的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/0ciLq3IKSlSvhrH73kFIVA/zh-cn_image_0000002815579366.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC687FF08C67D180F7CD30AFF3D397A92397B5049A943295C14E382F2AF2512F)

   主要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/izGkoGmzTNKHzXb7gKjlig/zh-cn_image_0000002843779123.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=F04A27E1DC6D2318454F57093094C09726860BCF5F115586A91B78312F9E94E1)

   次要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/99wHdKpuQOOQPZcThkD_ew/zh-cn_image_0000002815739332.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1A5FA7FFA82A83044CE1E3005B97367F9B7AC623E7160C89CFB173D8E136768)

   功能区配置：支持卡片信息和删除功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/GciNDNjPSTGrkFTi-mTceA/zh-cn_image_0000002843859105.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=578E10B0E9B731AC7DE96B3E6EF011795CD6AFF5A27FAA52162E3DAF608F8B50)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 用于控制钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/sngtHCXFQNKluSa3mTwqRw/zh-cn_image_0000002843779125.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=226D90443DEC29792E76A7A92EBC931DA398FCF71CC7494EB1992AD739FA9646)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/7X7_lYzhT3OeE8Nwh3XoFg/zh-cn_image_0000002815739334.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AB11087EE9C14483B10F290A84590A8159EACFF089D081117DFFC5301774E1F)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成活动/景点门票Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/9C_MM0cjQSCNB7h_z7FnXQ/zh-cn_image_0000002843779103.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=98CAB9DF772C52907CFD415B74EA9C9C190172CE8C8B2BE029B8E7BD2D372B0D)
