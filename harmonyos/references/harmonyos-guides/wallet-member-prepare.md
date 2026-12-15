---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-member-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 会员卡 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:23+08:00
doc_updated_at: 2026-09-24
content_hash: sha256:302871c9f75c76bc5e371190fc2f4cdf2d07ab8582731219eaf145a669addfc7
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/BOwHNXiHTTKmA7-AndLxdQ/zh-cn_image_0000002834466411.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=F735337BB48B5C5CA71AF4C96B2B248CE3EE0154451A87D9110BB60F18FEB0AB)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/ipRraVziSyqDuHyiawgrkg/zh-cn_image_0000002806146658.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=897AE7B72F7BBDDD31D1DB9173AC2D2F1E627B5A12F7B44AF43C067ABA57B34D)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/akwEjUP2Q3iRKfRtJKTcoQ/zh-cn_image_0000002806146660.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C20A19D73AAE1DD04285B53BBB72B92C0F25A3FAC225D90961164A1348D8F29)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/krvvyvXRSvCAknUDlDGneg/zh-cn_image_0000002834386421.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CCD944E88AB7C48C3BBA1419D8ACB832FDA2C2CC6218F6492BAF65FE0C34746)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/NR_u56JJSuufm99TpUYSog/zh-cn_image_0000002806146670.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E8D06D5529BB8603F0FE6F2742F503067B77048992FAD3A5FCA609D7E4E6734)
5. 配置Wallet Kit服务参数：服务类型选择卡，服务子类型选择会员卡，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/6VkE5Fu8T9S-TafcSrHEtQ/zh-cn_image_0000002834386431.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=2978B062EE1BCD754183EFAB242FC82F0F16D5A8B119218D75888946AABD568E)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/NtjK7W8xQDySCzcokIWTTA/zh-cn_image_0000002834386439.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D43E08F71F9608DB0CC89B3D15B692F6DEBF410C803CC71F97BD8366AD2E8A8)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/nnDAQ3OHSN-_AEGiECfX-g/zh-cn_image_0000002805986750.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=03585CC2BD70694DE1356C9C039A778DD054D32A40A1EC9BE3EFE7F9369188B9)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   个性化信息配置：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/fqvc492nQhuqGsJDFTNUjA/zh-cn_image_0000002834466433.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=92D3464CB16D1689954CF585DCBA7BF57FE0CF82DE291BDBF4A6EC1A50553646)

   | **参数** | **说明** |
   | --- | --- |
   | 是否展示前缀 | 是否需要展示个性化字段的前缀（如：“号码：8888”），如需展示，可以自定义前缀名称，勾选字段后可预览效果。 |
   | 文字颜色 | 个性化字体颜色，可以用左边的选色版选色也可以自己编辑要求6位十六进制色值，以#开头，建议用默认值#ffffff。 |
   | 文字位置 | 用于控制个性化信息在卡面展示的位置，有靠近底部和居中两种位置选择。 |
   | 字段位置 | 按需勾选需要的字段，按需配置前缀值（如果勾选展示前缀），文字大小（建议默认值14），填写示例值，右边可以看到预览效果。 |

   功能区配置：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/icjyMoQcQMSwX-ZmYyFa8g/zh-cn_image_0000002806146680.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=E627DA3D813CB4254FDD31BE1F2DD00FD1606E6E51DD8AE114B2445A8609BEC0)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 用于控制钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），是否提供使用记录查看链接，选择后按照提示配置即可，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/TK4SyokmT3GNkUInuRh1dQ/zh-cn_image_0000002834386441.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3FE09E49F04B10F23C960CAD45451B53B684DD15B154CE81B3926DB550F261F)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/PLptiPQORwKWa0Xro07l4Q/zh-cn_image_0000002805986752.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE33E29E15EB0E3734671A86510F12E261CDD4BB4E6E9317C11BC9307511F470)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成会员卡Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/c5UZMg0YRiimfsJDX9BPyQ/zh-cn_image_0000002806146674.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0B4FF0D1518CC4CAE10B2E7F48E9D3063D3D99CCED3B336659784F0245F722E)
