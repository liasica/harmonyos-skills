---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-ticket-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 活动/景点门票 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:51+08:00
doc_updated_at: 2026-09-24
content_hash: sha256:0e0a48869f298f01a8a8df08e4734e9ee391a4e10a2bcac856ed3df926836655
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/5Vce2TM4Ri6o4jMD6DQCDg/zh-cn_image_0000002798152968.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=F42E016AE9C25645CBCE5A07FDA5FCA79EF1E6FBD7C759C1C19C187BA73661D5)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/TSr94Xz0RUeXY9LcZzr9cQ/zh-cn_image_0000002797993040.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F60FF2F296F2DDEE23463319A9335CA8EECD90A0F2CC59945E09D9E8621128F)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/HQMGDPYUTX2-HdwtcUOFLA/zh-cn_image_0000002797993042.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=15D6B805F5B9A1921EBD4862271077653C35A89E04FFE6D8513A9D4169498EED)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/KAsbPRrDTqyjHeFkL2a8iQ/zh-cn_image_0000002826632909.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=28438019806D51B3104A08814A2EDEE7111D62679ADCE0E7639859E491F837F4)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/mkAhDZKiRlaCQJB6as-_AA/zh-cn_image_0000002797993052.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE89FF4CC94F88090A6E377A5A7FD33AB891671F0A99F770B09A1459A04A5424)
5. 配置Wallet Kit服务参数：服务类型选择票，服务子类型选择门票，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/-rZcXLnQRouLPn0EZ25p2A/zh-cn_image_0000002826632919.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=53413583A1DB85C31ACEB3D9AB2F7E7B51980548645B92327182CC0D34C376F8)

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
6. 配置NFC&二维码参数：可展码通行，但不涉及NFC，默认在用户华为账号登陆的所有设备可见，不支持动态二维码，推荐配置如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/4QZyudrRQZWkj-IDn3ntXw/zh-cn_image_0000002797993080.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8920A6214D6F75CA4B44CF487D9DAC8AA025FE36B494B7158C8BD2D99C4EC7A)
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/Pg19CWLkT0myOMehx4j7ng/zh-cn_image_0000002826632947.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=427463F4260DA3332B172610EF5195084EC1AA0BD2C95370D37F9256A5F2BDB1)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   基本信息配置：可指定背景色、字体颜色、LOGO等，并输入样例信息查看实际活动/景点门票的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/XMNbb3O-TWKmYVkMsXKERA/zh-cn_image_0000002826513007.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=A620335E18F1050385787B28330A39E15D371523326CEBAEAA7CA8C18C39809F)

   主要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/fADkyvzuTmGJgDCnlf9cZQ/zh-cn_image_0000002797993076.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF3BE18E673F24D0DEBF18522F9B39CA006CEA35D88FFA5335E3CED114494EBF)

   次要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/G7--0tP6SHyf8Kwh61jxrg/zh-cn_image_0000002826632943.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFA68B1B2E9E0C42D46E4B323D4C881B53042065BEBABB4D08403789CA2720AD)

   功能区配置：支持卡片信息和删除功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/eLThBbAZS4KjW2D2lMNKrg/zh-cn_image_0000002798153006.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=20331FF9B7AC36A0156FDD83CE4EDAA189669347B605CC102EC6D97B61706BA1)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 用于控制钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/l0ISu1Y6TB-HD_dc63xz1A/zh-cn_image_0000002797993078.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6112CD7BF270B4D997AD6CE2714F11C7906617F7760C2261FE516C6751D9C96)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/Ww0OKvxWSVKdqNFyOSLoqA/zh-cn_image_0000002826632945.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1F68C2C91D84636147F328F150635285F7BB098452C438CCCBE44E63E1E8BD0)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成活动/景点门票Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/_Kw1aTwVQ9-JFpodiXP7uQ/zh-cn_image_0000002797993056.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=B14CD3168EF17EDA6FDA387EC9BC5183F73CF5B482D1FE36DE16732EA5A5ECE6)
