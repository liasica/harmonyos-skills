---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-park-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 园区卡 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:51+08:00
doc_updated_at: 2026-09-24
content_hash: sha256:7a12970892775d1fdabead9be956aa4187ba3e3fb6f1a8915cc4b6a6726fa30f
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/VFSJkJLiSPGdIQ5Bo507Kw/zh-cn_image_0000002798152968.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E000493801FB7E84044EDE412C22E4811818686E9EC3A8D6598F27926ADCE4A)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/fkdFXPjSSdK4z_pvVO3LyA/zh-cn_image_0000002797993040.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E2A70B546D5123AEAA4365DA2D64DDD68A8C576E48ACF6FA3A4851DD0D49642)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/q6yC-ytfRtikChCHIKdrhw/zh-cn_image_0000002797993042.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=01880271C719D3961666CDE7486C72AC759E7E4887BC7D52F7EB45BC32FA3E85)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/GMGVY9v4SdGXjeCN0OnKWw/zh-cn_image_0000002826632909.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA5B6418B1DFD301CC16AC291DFF6C89E3C032D97FB5D29B81414686B598A346)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/cksswAo3Sz-k9sgNfSoaQw/zh-cn_image_0000002797993052.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7643AFAA16BF596C973428DDFC7FF4FB407534BDE4AF762A752D27788F9C6A7)
5. 配置Wallet Kit服务参数：服务类型选择钥匙，服务子类型选择园区卡，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/TLdLwHE0TS6KYVe-mJLJeQ/zh-cn_image_0000002826632919.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA38532D5FD679C8F1F46934A162E9B2A32220C579E7460735D5AC0CE5533776)

   | **参数** | **说明** |
   | --- | --- |
   | 服务名称 | Wallet Kit首页列表展示该开发者所有创建的服务时，服务名称用于区分不同的服务。建议命名为公司简称+Wallet Kit+应用场景，长度不超过64个字符。 |
   | 服务类型 | 固定选择“钥匙”。 |
   | 服务子类型 | 固定选择“园区卡”。 |
   | 服务项目 | 选择接入的服务项目。 |
   | 默认卡名称 | 在钱包内显示的默认卡名称 ，长度不超过64个字符。 |
   | 服务号 | 开发者服务号，用于区分不同的项目和服务。建议格式为【hwpass.公司简称.项目名称.pass.服务项目】，须以hwpass开头 (自动填充，无需输入)，可为数字、字母，长度不超过32个字符。 |
   | 服务公钥 | Wallet Kit服务器认证开发者身份的凭证。依据页面上的"公钥操作步骤指导说明"生成公钥并回填。 |
   | 服务器地址前缀 | 开发者服务器地址，用于Wallet Kit服务器在开卡或删卡成功后回调开发者。如果不需要回调结果，可以不填该字段。 |
6. 配置NFC&二维码参数：按需选择卡片激活设备限制，默认选择开通NFC能力，开通NFC能力，同时需要配置应用ID和文件参数，按需选择二维码配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/S1QzCz8tTeWWRkjI6ncbQw/zh-cn_image_0000002826512979.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D80B795A5183D87CA24016F9AA892634AA47E1D4B563B2CDBC7BEF881F66656)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片激活设备限制 | 用于控制设备激活限制。  单设备专属：激活后仅限当前设备使用，更换需解绑。  多设备共享：统一账号下支持多台设备同时激活。 |
   | 是否开通NFC能力 | 园区卡默认选择开通NFC能力。开通NFC能力，同时需要配置应用ID和文件参数。 |
   | 应用ID | 通过“获取AID”按钮创建新应用ID，内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。 |
   | 外部认证密钥 | 用于离线读写卡时外部认证校验。内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。 |
   | 文件参数定义 | 密钥信息，用于对指定文件区域读写权限的控制。内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。 |
   | 是否需展示二维码 | 用于控制是否展示二维码。如果配置展示二维码需要配置二维码配置。 |
   | 二维码类型 | 用于控制二维码类型，如果是动态码需要提供相应API接口以便钱包实时请码，参考[生成展示二维码](wallet-park-scene-qr.md)章节实现。 |
   | 是否可反馈交易结果 | 用于控制扫码后是否支持跳转到成功页面，只有动态二维码才支持，静态二维码默认配置否。如果配置是，需要提供相应API接口以便钱包实时请求扫码结果。 |
   | 刷卡页是否默认展码 | 用于控制刷卡页是否默认展码。 |
7. 添加预览信息配置：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/1yL3FdgBSIqZDYQGNqxR5g/zh-cn_image_0000002798152982.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D021598848D5111C1020C348460B2D78F67B5FFD4233BD8DA85FC54ABAD961A)
8. 详情页信息配置：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   个性化信息配置：按需配置是否展示前缀，文字颜色，文字位置以及字段位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/zXyfLVN4Qlycz6zTIXurlg/zh-cn_image_0000002797993054.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC78D80EA3AE7957619974D0E30858E2261F941931465ED9AC78BB7C61D1AF51)

   | **参数** | **说明** |
   | --- | --- |
   | 是否展示前缀 | 是否需要展示个性化字段的前缀（如：“号码：8888”），如需展示，可以自定义前缀名称，勾选字段后可预览效果。 |
   | 文字颜色 | 个性化字体颜色，可以用左边的选色版选色也可以自己编辑要求6位十六进制色值，以#开头，建议用默认值#ffffff。 |
   | 文字位置 | 用于控制个性化信息在卡面展示的位置，有靠近底部和居中两种位置选择。 |
   | 字段位置 | 按需勾选需要的字段，按需配置前缀值（如果勾选展示前缀），文字大小（建议默认值14），填写示例值，右边可以看到预览效果。 |

   功能区配置：按需配置充值和卡片信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/My1D7UTjR62cDM5b2rfMTg/zh-cn_image_0000002826632921.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=72140CB8D118C16FA338F7695C4C4023EEC170072E56DAAF220A0B283361D82C)

   | **参数** | **说明** |
   | --- | --- |
   | 充值 | 用于控制详情页功能区的充值功能，如果需要充值功能，需要按需配置充值跳转链接，在卡详情功能区点击充值可以跳转配置的充值页面。 |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/CbmcELRzT165Y4OsGDcN8A/zh-cn_image_0000002826512981.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE00958B3A84A6C2895AED059FBEDDED57A4424E61724C15F541D7782B82708C)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/a3bMu2iOSnOBsNgWaeDBUg/zh-cn_image_0000002798152984.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3567412347AED6F86B8280D160ADDA4E58354F91A9D72C0A04759627589DC2E)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成园区卡Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/8P4UIlMlQf-iP8CluRlT0w/zh-cn_image_0000002797993056.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F9D36F95648BE89C8565F931CF41416EEB1868AD6777A0D1DAD9449449C1122)
