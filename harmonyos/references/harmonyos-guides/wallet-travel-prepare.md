---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-travel-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 出行凭证 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:54+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:30d8a75997600a92df79cfdc2952fd7ad6af9a77278bc7133222f86ea6c774cd
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/-HD97jOBSh-EOFfcWG6BSQ/zh-cn_image_0000002810525192.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=220E11C8B9C5A2980410F77EA41BA774729C142A6315089E859BC94559E40F67)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/AbF3KvygTlSLzW3l3VYNeA/zh-cn_image_0000002838485125.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E18AA252CF887E9E185F4B1ED01A33321A86C68F9B5BD71A1355DD912DA0DD3)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/9XG4mQSLQcuyhc3zxgLirQ/zh-cn_image_0000002838485127.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=54639F7A0DDC8A121535ABFB80271A0DEDD73C1EF7C012E8D8BC61E2C1D475C3)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/TAISpt0hTYa4pzHltdX7Vg/zh-cn_image_0000002810365200.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF447B8EC3EBA90D58D7534ED8DED622D7F715854A8D722438E9CD9FDC4B2847)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/w6aCL5pNQFayx6QBp89MrQ/zh-cn_image_0000002838485137.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E4936F6A6D28EF0397EB4CB35A218070F769CE14FDEC2D1E72B7FCD99EF3ECE)
5. 配置Wallet Kit服务参数：服务类型选择票，服务子类型选择出行凭证，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/3yIyyIFRSqCIvwn-kGY1vQ/zh-cn_image_0000002810365210.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=49F9C041BF795E4E4E5767CB66CC3CA550F9D81336E94905292E16ACF5D10F73)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/t_nK2lDOQ--70mkhywUtrg/zh-cn_image_0000002810365232.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9AF0D47B74A488318F953D1D768731A74546FF6615B7581FE59088EC8B6A7F1)
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/CafCgjTBS26KlCfm2dWCdQ/zh-cn_image_0000002838525131.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=4500C692649652A2CBE544C766131C8B6966E8E5800E6CC62C7E48805E6F9585)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   基本信息配置：可指定背景色、字体颜色、LOGO等，并输入样例信息查看实际出行凭证的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/MnCAZpFIQPyj4SKXmKE-tQ/zh-cn_image_0000002810525228.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=B13031C5944878C1F3893489891A2878A61A8A668570E864B570A87A71989936)

   主要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/s_S5NSo0TJ61O1jVIuw32w/zh-cn_image_0000002838485161.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8BB07B750152D6B8C70E8490B160559D259C9E7CE5FC013B5D2B51CE7E8A824)

   次要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/PD5rRnI8TGGBeCjnIK_whQ/zh-cn_image_0000002810365234.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=8953EE6B8D9BBEB6C0D4DC21E29C0853134828804E4C14366F32D5C08DCA9D08)

   补充信息区配置：该区域不展示标签，仅展示内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/oVgnAMarTui89lIk1gFq1w/zh-cn_image_0000002838525133.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=484BC854E45730A6DA49EE7D1EE2E9CF79C4F0C2767E9B93676CB555717680BF)

   功能区配置：支持卡片信息和删除功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/8P7GTHNNRIuNMYtTo6kKmw/zh-cn_image_0000002810525230.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CF47EFE37D6F7D467BEE6E4FE6B8290E6E44CFB697B5B8A2220B31AB2AA9EE0)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 用于控制钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/-9C2u6mxQqGwXgtl747dqw/zh-cn_image_0000002838485163.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=98C97E804C5F5B49D27A60891196C580359049EEDBDEF17374252E1A1A02ABCE)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/KqTnAfETSeaII95H4N__eA/zh-cn_image_0000002810365236.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D201233853019DA719652411E92BE894B2F374E636F41C44852FB72F22B83B9)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成出行凭证Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/N4FSG9bsQbuQvVn0TO1Euw/zh-cn_image_0000002838485141.png?HW-CC-KV=V1&HW-CC-Date=20261218T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=0449EEC3791F02BF5B4ECCD9CCEF3FB17C8023D2D8D064DF7D57A288B28A6AF6)
