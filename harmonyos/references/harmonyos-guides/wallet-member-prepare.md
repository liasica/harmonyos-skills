---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-member-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 会员卡 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:54+08:00
doc_updated_at: 2026-09-24
content_hash: sha256:ed69ab7fff0cbd8a8e9ac7c10df9711c45b5319a8f24824f2dc1cb91f2299433
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/rANHm36bQE2bxbeE387jrg/zh-cn_image_0000002810525192.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=95D0596B1EE065C4A80346B71F72E9FFD40B5BB84496814317E383F69BF2F1D6)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/Le5W8cAVRgS85eMBlUIV0g/zh-cn_image_0000002838485125.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D6F2218BD27C07D6727C8F897C830A6ED4EDC9E835804F3147384CFAC2B44D8)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/loEDeMGhS8C_SW-hLp3NGw/zh-cn_image_0000002838485127.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=667D03D97EF99E294F41DCAD4F36B1B38A2C689F20D60F876D5A3D7B0EA90AB5)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/B-viosG1QziRJXjE9-N2RQ/zh-cn_image_0000002810365200.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=29DDD019F3674DA982D262E2A8CCF43F40B231F40E99A66DA6BBBDC86C94ACA6)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/ZsXRYYNUSBOxMAV8mYxe0g/zh-cn_image_0000002838485137.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B9C80F7CDAF12ADC6B01EDC4958C0D0B637BEE73E8163FAAC4A6EA2E5E8D4E0)
5. 配置Wallet Kit服务参数：服务类型选择卡，服务子类型选择会员卡，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/iCMh_Al8TcS9QLHWOnUVBg/zh-cn_image_0000002810365210.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=35B5D3B3203CE8D85D75994BD9C4DAAF3D93F7726C301D252282FD001C81C64F)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/J3cp4m5cSKG9sQhPZvIDvg/zh-cn_image_0000002810365218.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=68495986EBEDC55B6E5ABB05DE3AE3B4E9BEAC486B8B13441C0BD01C8289C8DF)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/LV7YzmVlRG2Zm4KxYigpZg/zh-cn_image_0000002838525117.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=68E61FC2BBA8C4D25C2784584CDC715B1829C43CC945D0ED5783CB820CEDD5C7)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   个性化信息配置：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/5UXyrKOjRjqAT9u58dKrww/zh-cn_image_0000002810525214.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=216D9B2D63ECFA8203AE4C1A288A70017395C3223716F96749DC7F92C9A71641)

   | **参数** | **说明** |
   | --- | --- |
   | 是否展示前缀 | 是否需要展示个性化字段的前缀（如：“号码：8888”），如需展示，可以自定义前缀名称，勾选字段后可预览效果。 |
   | 文字颜色 | 个性化字体颜色，可以用左边的选色版选色也可以自己编辑要求6位十六进制色值，以#开头，建议用默认值#ffffff。 |
   | 文字位置 | 用于控制个性化信息在卡面展示的位置，有靠近底部和居中两种位置选择。 |
   | 字段位置 | 按需勾选需要的字段，按需配置前缀值（如果勾选展示前缀），文字大小（建议默认值14），填写示例值，右边可以看到预览效果。 |

   功能区配置：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/PkKQE_ovR9GdI5el3VQf2Q/zh-cn_image_0000002838485147.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F30EA81E7469665D342CBE73A20E3A76EE06C8AA081475A2BF66A51422F3571)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 用于控制钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），是否提供使用记录查看链接，选择后按照提示配置即可，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/ZvxUcHdZTpKwagUqPIaj4A/zh-cn_image_0000002810365220.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAE7B949E64B35F6A971E3ED7182EF2DE280C936EC4F3D37E656822CB0E73295)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/grAEH34kQ-eRRsfW6nkzxg/zh-cn_image_0000002838525119.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=B47BC503338E804A3591F4F15EF3BF76D4DDF388859EF791B03B689FFC5D0805)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成会员卡Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/8EUeH1zIRgKIMBLyClDeFQ/zh-cn_image_0000002838485141.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=C25D3BBBACB15B38009E855D842033E8D199C0A0E8ED285475347AAFBD83F5DF)
