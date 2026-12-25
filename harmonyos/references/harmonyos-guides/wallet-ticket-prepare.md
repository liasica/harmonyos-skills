---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-ticket-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 活动/景点门票 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:45+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:30158aebb70294d79d30f0c3d8b310bf55572fb0d5293a70b0663ce45692777e
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/rKEB4d6ETj2SegogpYwwng/zh-cn_image_0000002812746346.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3D55EFE676C07EE8DF0CA192CF12E2C91C9DBF2F35BF5196619CFC0947B7B6D)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/12MrJD4JTk28fKdquPI3OQ/zh-cn_image_0000002840746189.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CF98F2794DA89D66FB082A336DB9B72AD99FA11E915B56D319D1911CCDC5654)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/ApQCIdVzQQGpK6nOT1jVRw/zh-cn_image_0000002840746191.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE4C61B60868A7069F430E104F7389AA6249C32D554437020FF9B7F46F59D3E9)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/BdEXzFDlQMqMtqIG8fFksg/zh-cn_image_0000002840626201.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=22DED41E1D0A74866C1D36AAAB8D346A0E60A530C9AFFF1EFC1F01473F21CFF7)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/eRWYmxWeQ8Wdhks0jn3yjg/zh-cn_image_0000002840746201.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C860DAD4DD137D62AD69CBED46F165D5F0A3F036F93AB8E16F9DE6BD995922E)
5. 配置Wallet Kit服务参数：服务类型选择票，服务子类型选择门票，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/E6WSDjd1TJiFxU9fhedCOg/zh-cn_image_0000002840626211.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=640065FD87D5E156BE14C106B8D518D3252418DAD5CAFE60DD894A331A19985E)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/JDokhRBrSGmvdIL2RKl9vw/zh-cn_image_0000002840746229.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BBBC17769FF5E0E10C8DAF4764429356173CA45FFE2C5C543EA70FA455462CE)
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/5cWzESHHRB6AsT1cbo3PNA/zh-cn_image_0000002840626239.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2A804960DFE048899F030C3F7F2F0149C47826E84481F084FF5B109AC56BF37)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   基本信息配置：可指定背景色、字体颜色、LOGO等，并输入样例信息查看实际活动/景点门票的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/ewq67-S3QQCrbiT6ELlaGQ/zh-cn_image_0000002812586384.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=00271FAD7649FF632806CDCCD9844E20CA1C9BAA561A4BF6B459E86650F3891E)

   主要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/AfMcfp0rShOCzoJZqI0y6Q/zh-cn_image_0000002840746225.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=1245C4AB25DEBDC98338A120674904E5DC70D7EF627E5408A04FFAE71E8B8646)

   次要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/ETbbqUhDTau479BhijDXLQ/zh-cn_image_0000002840626235.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DE03761CEE7FB86916AB421F1DE4E1C23481A0750DB10CD9DFAADACFEC90207)

   功能区配置：支持卡片信息和删除功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/drXKcgo5S7iqaskou79HDw/zh-cn_image_0000002812746386.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=59AC84CBF36051E447A819C4425E1C4EDDB25E9E2369ED04D08F4DDA96E1E07F)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 用于控制钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/ZIVd8YfDT0qUfLYOrPp0dw/zh-cn_image_0000002840746227.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD3F708FCFB30DC18DC380C2395C4E86BE4919454448AB4411C36F607F1265A3)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/OXIj-0OBRlqeyVuK35C4fg/zh-cn_image_0000002840626237.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=CADD5BD21B5B0BD2440B9CD0717116BC8B55CB39F7E507D3ACA05EB990555830)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成活动/景点门票Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/YQceMq1gQSypX5wnn4dPVw/zh-cn_image_0000002840746205.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5004A5A1DC35D148B8173688B3A4EAD8584CBCCE03E9B2A08D7A30AAB8B21A0)
