---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-hotel-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 酒店房卡 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:55+08:00
doc_updated_at: 2026-09-24
content_hash: sha256:a6f8a362cf58df555f46b0802eb1bafe6802ffc4fbf789a6372d775e822bf58c
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/WHszh0VmSDOvMthmQW6jnQ/zh-cn_image_0000002801308398.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E723989E8C34DC89F8DBFBD84B660CE262ED525A95D4C301C13CC771CF67DAE)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/3kEysTZ5SW6dfN_8I9a10w/zh-cn_image_0000002801148458.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=18A4E75D3976B6FB7A73426D69BA92A898C8BE765F8832588389CF528E4D282A)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/l90U28-4QNGjqCKQXTFf8A/zh-cn_image_0000002801148460.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DED824854808968BF2408A69587F82BA0FE6342750A7D1E0652AF96D915ECFA)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/jIz0uJLxTDaAUSvND7SMuA/zh-cn_image_0000002829708315.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=7355AA9F77439D9645381E06ED10A2ACB9DB139DF79B0935CDAF67C4676F98A8)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/ZU0tBIcVRxSro6yU2JZoVQ/zh-cn_image_0000002801148470.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=681877FCF5308B7FA337A84E772469951CC73A058C2089616B14F3141A486FD2)
5. 配置Wallet Kit服务参数：服务类型选择钥匙，服务子类型选择酒店卡，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/oaDM--ImQ-Wj48WJF9c1tw/zh-cn_image_0000002829708325.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=35B5F78C4F1EAD02897813963F1AF7EC34F424EDB48C19A3D350418C5D6B7432)

   | **参数** | **说明** |
   | --- | --- |
   | 服务名称 | Wallet Kit首页列表展示该开发者所有创建的服务时，服务名称用于区分不同的服务。建议命名为公司简称+Wallet Kit+应用场景，长度不超过64个字符。 |
   | 服务类型 | 固定选择“钥匙”。 |
   | 服务子类型 | 固定选择“酒店卡”。 |
   | 服务项目 | 选择接入的服务项目。 |
   | 默认卡名称 | 在钱包内显示的默认卡名称 ，长度不超过64个字符。 |
   | 服务号 | 开发者服务号，用于区分不同的项目和服务。建议格式为【hwpass.公司简称.项目名称.pass.服务项目】，须以hwpass开头 (自动填充，无需输入)，可为数字、字母，长度不超过32个字符。 |
   | 服务公钥 | Wallet Kit服务器认证开发者身份的凭证。依据页面上的"公钥操作步骤指导说明"生成公钥并回填。 |
   | 服务器地址前缀 | 开发者服务器地址，用于Wallet Kit服务器在开卡或删卡成功后回调开发者。如果不需要回调结果，可以不填该字段。 |
6. 配置NFC&二维码参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/GEBwpCYyQbq1SAvNrgf-WQ/zh-cn_image_0000002801308426.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EB9D00E31A90B7EA9A5038B24FB48CE089DE1B7B337A2E856B7C905E8ACBCF7)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片激活设备限制 | 用于控制设备激活限制。  单设备专属：激活后仅限当前设备使用，更换需解绑。  多设备共享：统一账号下支持多台设备同时激活。 |
   | 是否开通NFC能力 | 固定选择“是”。 |
   | 应用ID | 通过“获取AID”按钮创建新应用ID，内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。 |
   | 外部认证密钥 | 用于离线读写卡时外部认证校验。内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。 |
   | 文件参数定义 | 密钥信息，用于对指定文件区域读写权限的控制。内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。 |
   | 是否需展示二维码 | 固定选择“否”。 |
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/RkqXjWtvQGiOJ6UYpew0mg/zh-cn_image_0000002801148486.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=93C5B400A134F36662C0B80BF1BEE034F4EC873D75A9F5F97CFF0A0E1A9CB9E5)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   个性化信息配置：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/nB5AfYy-TwqqwZOcn_ELjg/zh-cn_image_0000002829708341.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C1AD72C5F91C2ED545F3D95F1D1502A00002EE6A7E03422898E87670318F4D8)

   | **参数** | **说明** |
   | --- | --- |
   | 是否展示前缀 | 是否需要展示个性化字段的前缀（如：“号码：8888”），如需展示，可以自定义前缀名称，勾选字段后可预览效果。 |
   | 文字颜色 | 个性化字体颜色，可以用左边的选色版选色也可以自己编辑要求6位十六进制色值，以#开头，建议用默认值#ffffff。 |
   | 文字位置 | 用于控制个性化信息在卡面展示的位置，有靠近底部和居中两种位置选择。 |
   | 字段位置 | 按需勾选需要的字段，按需配置前缀值（如果勾选展示前缀），文字大小（建议默认值14），填写示例值，右边可以看到预览效果。 |

   功能区配置：按需配置详情页功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/Bzw0VdZVRfOXJRUiIYpFfw/zh-cn_image_0000002829748283.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=90D16639D614DB7DED5711E8113B36B3B011469A19604344E26B0321B15A147E)

   | **参数** | **说明** |
   | --- | --- |
   | 刷卡 | 支持刷酒店门禁及梯控能力。 |
   | 查房间号 | 查询当前预定房间的房间号。 |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 支持钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），是否提供使用记录查看链接，选择后按照提示配置即可，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/PIzJ6ck3TFazZJ7C2wkrhg/zh-cn_image_0000002801308428.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8980915981750FDCE06C246E9BE6BFE98BE4F8E465C876133C24B4039AC0092)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/u0fqvhEXTLahm0oQ5OSGDA/zh-cn_image_0000002801148488.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7D6AC80054E4B734769AEBF0E4D56871611E97F9D0290FB1EE37D5E33B998E2)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成酒店房卡Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/Pqei-DdFSECUybz0zWERdQ/zh-cn_image_0000002801148474.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=B38CAC11FC61C5AECAE46631EB01AC467B37F476D79BE85383CBC2BDCF38BB17)
