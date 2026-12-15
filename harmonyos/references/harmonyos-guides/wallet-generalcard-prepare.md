---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-generalcard-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 通用凭证 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:24+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:7fb9b123440675b87b4b8e3a1e06828f6a2c35b3fd3a05d7971b8aff7f2f6cdc
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/mADKeXEoSzKIyzMhbGN-2g/zh-cn_image_0000002834466411.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=425A88CF183FB7F757D203595E7A4B7A7126E248D80ACE89D6DDC082523000C2)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/h0Z5XhCKTEufBNOZeR0B1Q/zh-cn_image_0000002806146658.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EAEB06803F77C45C50D58C4C0A43472B5B63DB16676072532B1256CA8C4D994)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/hlptZZY1ToygOmvMdAV5OQ/zh-cn_image_0000002806146660.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4A8ADEE182396C2580D2AE503D4E4F8D9163DA143D5E4BEB65D96E7B59863A7)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/N-0hnnODTX2g7HHw2WwmJA/zh-cn_image_0000002834386421.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F81F27B72A35DBF2100A05CDCF46457137B0F17251375CEEBEC019FF29B1F17)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/IFrsPyeQQeOrIlZ0S0H6Bg/zh-cn_image_0000002806146670.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=A305A93D3AB58BDA064E77E80629367617648CB1876497A04538D98B48342A3F)
5. 配置Wallet Kit服务参数：服务类型选择票，服务子类型选择通用凭证，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/Hghhs8aCSGW-yw_kJ4kc_A/zh-cn_image_0000002834386431.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=B84EB312797914BA4EC871055B5FD017714208D36808505F4116D428E4F31C44)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/27YrWbf6Svi89Tk4m4hp_A/zh-cn_image_0000002834386463.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DA39BFE85E6858519E4049C2BDAC5E22ABD39DC4C6392570EF8699D2F0C6CD6)
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/3Ta5l_tDRASXkdRMo6W3zQ/zh-cn_image_0000002805986772.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=96B7D4096361A0D1F37A02BFAB1C51490F63CB3DE25201A5216D436460D5E5D7)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   基本信息配置：可指定背景色、字体颜色、LOGO等，并输入样例信息查看实际通用凭证的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/oSl-QVIrSJK4a3o3iCER2g/zh-cn_image_0000002834466455.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=040CF128CCFE39370CE2EA3FD4AA3CB9A49CD3A0259E84A9DA468BA4EFB8A8DC)

   主要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/EK26HrOJQvyX73NWOVaR8g/zh-cn_image_0000002806146694.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E9B6EA812BFAE325C41D0A18DCB0859F3368109E4B216123348C3FFD75C3AFA)

   次要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/W6fvy5vmS0OPE4B62QZoOw/zh-cn_image_0000002834386455.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2DA13B9F44BD55785F4B7FC6F8F8B09592309CE31D2F5D14A76349A64BB3861)

   功能区配置：支持卡片信息和删除功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/l2jtUVBMTN6UOAKRx4buyw/zh-cn_image_0000002834466449.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=8302E37F55158B22C6002D5DD047F59F8420ED1B20435FE385BB1E679FC123F5)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 用于控制钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/SNW42uN8SJKw9rD1LsanYg/zh-cn_image_0000002806146696.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=57296854FED3E7EE272C85778B04AF48F2B15FB44F45B03376B0A599182F3DBF)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/g50numXjRIWNR39cdlBzEQ/zh-cn_image_0000002834386459.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=290358D7EE4E4EBA64AF5B75ACB9FD5E10A929259D631FA0FBBBE9F66230738B)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成通用凭证Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/YVf8e1BHS8CKDEWzGSG8uA/zh-cn_image_0000002806146674.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=430BF9F8C3698EB5562E5DEF48416187D3C4C16774A96DA1D272AB54F6AF28C8)
