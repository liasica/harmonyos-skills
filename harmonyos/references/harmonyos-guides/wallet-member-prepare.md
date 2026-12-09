---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-member-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 会员卡 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:55+08:00
doc_updated_at: 2026-09-24
content_hash: sha256:099889f6ffb95fcd91c13710b67b5794a1376b966e87e49e2b38af02827426c7
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/htYed-rJR2SXetUAYCo5FA/zh-cn_image_0000002801308398.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=12595EEF5D2436B71EB01E55F5B90D479E190AF184E139FC189FE5B83DC90535)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/VgasNIF0TBSmCnT5U3cT8A/zh-cn_image_0000002801148458.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=548FFF62783B682BD51D2B99634539B16415E97E19207351D1FAA88044ACEC6E)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/M1Rakc87SAyPVjwQVQKHGQ/zh-cn_image_0000002801148460.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=10A4A8CD02CCE97FEC14C94F1BFEC80B1BD01FD84DAF1744FDC6002E8F7F1CD2)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/4YTuf0v3QUCTzE7wSAnKdw/zh-cn_image_0000002829708315.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=962F5BCA87F6BC20AE2198EDE6084ECDBC68C5635CE31E2BC6FF8C3A765CBBF7)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/gvpvIvZtRri_iNSc-5Hhlg/zh-cn_image_0000002801148470.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CEB5F041AFEA6DEA607EC512CEEAD1F77D80B5E8F903FE1C961ABD1CCC1F58F)
5. 配置Wallet Kit服务参数：服务类型选择卡，服务子类型选择会员卡，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/cSdO2emZSDWTzk9d2UcFww/zh-cn_image_0000002829708325.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBCE3484C93201DEF7C1FB42DBBCB8AE55F8EFCE3455BCD639C4430E0DF695D0)

   | **参数** | **说明** |
   | --- | --- |
   | 服务名称 | Wallet Kit首页列表展示该开发者所有创建的服务时，服务名称用于区分不同的服务。建议命名为公司简称+Wallet Kit+应用场景，长度不超过64个字符。 |
   | 服务类型 | 固定选择“卡”。 |
   | 服务子类型 | 固定选择“会员卡”。 |
   | 服务项目 | 选择接入的服务项目。 |
   | 默认卡名称 | 在钱包内显示的默认卡名称 ，长度不超过64个字符。 |
   | 服务号 | 开发者服务号，用于区分不同的项目和服务。建议格式为【hwpass.公司简称.项目名称.pass.服务项目】，须以hwpass开头 (自动填充，无需输入)，可为数字、字母，长度不超过32个字符。 |
   | 服务公钥 | Wallet Kit服务器认证开发者身份的凭证。依据页面上的"公钥操作步骤指导说明"生成公钥并回填。 |
   | 服务器地址前缀 | 开发者服务器地址，用于Wallet Kit服务器在开卡或删卡成功后回调开发者。如果不需要回调结果，可以不填该字段。 |
6. 配置NFC&二维码参数：按需选择卡片激活设备限制，默认选择开通NFC能力，开通NFC能力，同时需要配置应用ID和文件参数，按需选择二维码配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/DGMQiwwhQTW8V6h9DefdYA/zh-cn_image_0000002829708333.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=07A9945AEDA9CADCD65B57A1A2BB2F215353775794A88D23395C54B36BA99C95)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片激活设备限制 | 用于控制设备激活限制。  单设备专属：激活后仅限当前设备使用，更换需解绑。  多设备共享：统一账号下支持多台设备同时激活。 |
   | 是否开通NFC能力 | 固定选择“是”。 |
   | 应用ID | 通过“获取AID”按钮创建新应用ID，内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。 |
   | 外部认证密钥 | 用于离线读写卡时外部认证校验。内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。 |
   | 文件参数定义 | 密钥信息，用于对指定文件区域读写权限的控制。内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。 |
   | 是否需展示二维码 | 用于控制是否展示二维码。如果配置展示二维码需要配置二维码配置。 |
   | 二维码类型 | 用于控制二维码类型。 |
   | 是否可反馈交易结果 | 用于控制扫码后是否支持跳转到成功页面，只有动态二维码才支持，静态二维码默认配置否。如果配置是，需要提供相应API接口以便钱包实时请求扫码结果。 |
   | 刷卡页是否默认展码 | 用于控制刷卡页是否默认展码。 |
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/EAzBABotTzW3qre6AgYkVg/zh-cn_image_0000002829748275.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFF2A1A85B7EC0C9CE72C87F97283A3B470493CB116D27AA24337A170851DBA5)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   个性化信息配置：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/fNzd9mLvTe-NH2tlRRAfZw/zh-cn_image_0000002801308420.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=4184D1124C2F2E637F53EB47EB004708FBA8CFF8F23B488A8DC11BB5B60BB442)

   | **参数** | **说明** |
   | --- | --- |
   | 是否展示前缀 | 是否需要展示个性化字段的前缀（如：“号码：8888”），如需展示，可以自定义前缀名称，勾选字段后可预览效果。 |
   | 文字颜色 | 个性化字体颜色，可以用左边的选色版选色也可以自己编辑要求6位十六进制色值，以#开头，建议用默认值#ffffff。 |
   | 文字位置 | 用于控制个性化信息在卡面展示的位置，有靠近底部和居中两种位置选择。 |
   | 字段位置 | 按需勾选需要的字段，按需配置前缀值（如果勾选展示前缀），文字大小（建议默认值14），填写示例值，右边可以看到预览效果。 |

   功能区配置：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/7gc3UF8rQ-6b4oCVNIl2MQ/zh-cn_image_0000002801148480.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D15CA0CDF36AA90F9E47462E619287BF88D6FCC9A9ADD6A9E67AE4B4F6A49CE)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 用于控制钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），是否提供使用记录查看链接，选择后按照提示配置即可，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/J10KqVOxRauzWyuOTvmdmA/zh-cn_image_0000002829708335.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=76647E424C8BA100FDD5CB38427EDB01D3BE9B5F849615AFCBEF9856D5F2F955)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/mhbPKs0gQ_mSJ9z1GONAeg/zh-cn_image_0000002829748277.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=7949D903CD4597D0466824FD27E9B3225706F78896022BBC9B61D8A0C1F1A13D)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成会员卡Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/qmbl6k6gQL2VG0PGpl4uEg/zh-cn_image_0000002801148474.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B2C2E63CFCF992E25E600F8AFD313DDD8FFC249A742567508D06F7AAABFAB7F)
