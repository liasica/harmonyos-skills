---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-hotel-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 酒店房卡 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:51+08:00
doc_updated_at: 2026-09-24
content_hash: sha256:ebd42e65751a6c7749139d0a369633a2a54b516bb8905e1d8aae703477a55c38
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/0nCWagCpRtWxKU-2AJJFnA/zh-cn_image_0000002798152968.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=A996E4B9D01AFBD51060E33A1FD1C23DAA64D5403DD80E892AEE4C1F32FDF948)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/z39An-_XR3WZ6cN3G6YFSQ/zh-cn_image_0000002797993040.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=32501DCDE2FAC5797E9D5ACBE1C23C43E4EBC1CA5049966B20804731C82F8845)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Ig30fL5WRZuX2xOb5al-zA/zh-cn_image_0000002797993042.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E8CF1968DFCA64D5260CCE2063204FA6FE6EA266E9C59C817CC2ED61BE802BE)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/AK84n9k6Rla6awofb-s-Hg/zh-cn_image_0000002826632909.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=899968684630237CFB24125455371E85A7E221ED1E6F4935F9F20CFBC95012BA)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/M79TuWLcRUGBCcnqGuzDjQ/zh-cn_image_0000002797993052.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=482D2D44DD70C70168BD109DBF6F6049D08481D6606F22A63BBE8BBCD2381156)
5. 配置Wallet Kit服务参数：服务类型选择钥匙，服务子类型选择酒店卡，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/evRK8YQ7Rv6RjpxO7f_3vg/zh-cn_image_0000002826632919.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=D00188F1D44B082BE711D89EB828CF98C7EBC13758652CDD7BE7C8768335489C)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/adKbzKTyRDqcUu3cGfxqpQ/zh-cn_image_0000002798152996.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7BFBC4D66651423500C8D164A98852B8D5DD2FC0956F5853FD833E5C12C554E)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片激活设备限制 | 用于控制设备激活限制。  单设备专属：激活后仅限当前设备使用，更换需解绑。  多设备共享：统一账号下支持多台设备同时激活。 |
   | 是否开通NFC能力 | 固定选择“是”。 |
   | 应用ID | 通过“获取AID”按钮创建新应用ID，内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。 |
   | 外部认证密钥 | 用于离线读写卡时外部认证校验。内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。 |
   | 文件参数定义 | 密钥信息，用于对指定文件区域读写权限的控制。内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。 |
   | 是否需展示二维码 | 固定选择“否”。 |
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/RkBqhgjURQ2-FFGbiSf3hg/zh-cn_image_0000002797993068.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=A02530668ACA6D6865C9926F7125FA4AF7B1874DBE9FFBFEEAF95A38DF7024EA)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   个性化信息配置：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/JDlxNXhKRl2TYOWRMVbzog/zh-cn_image_0000002826632935.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=C646C33627ED95D2290AC7A453C2113ADBE166DB717256ECDF1186F5E6F63F80)

   | **参数** | **说明** |
   | --- | --- |
   | 是否展示前缀 | 是否需要展示个性化字段的前缀（如：“号码：8888”），如需展示，可以自定义前缀名称，勾选字段后可预览效果。 |
   | 文字颜色 | 个性化字体颜色，可以用左边的选色版选色也可以自己编辑要求6位十六进制色值，以#开头，建议用默认值#ffffff。 |
   | 文字位置 | 用于控制个性化信息在卡面展示的位置，有靠近底部和居中两种位置选择。 |
   | 字段位置 | 按需勾选需要的字段，按需配置前缀值（如果勾选展示前缀），文字大小（建议默认值14），填写示例值，右边可以看到预览效果。 |

   功能区配置：按需配置详情页功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/T9TvCV3hQHCrc30ORa1p8w/zh-cn_image_0000002826512995.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FBE55C2593FE43B5356B4954CE5F5083C3D41A9D504427173FB9BD66B102CD3)

   | **参数** | **说明** |
   | --- | --- |
   | 刷卡 | 支持刷酒店门禁及梯控能力。 |
   | 查房间号 | 查询当前预定房间的房间号。 |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 支持钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），是否提供使用记录查看链接，选择后按照提示配置即可，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/2iHNj-FnRA2i9xwNwo2Khg/zh-cn_image_0000002798152998.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E5173157DADACD045D34DB2989D53F141FF88D80B85972B193D4BF4B168073E)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/nolSBm3-Qceg3Uu3f0sc5w/zh-cn_image_0000002797993070.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEFF5902CDBD9D7B071CB89F1235F9D0DD8E502D8032A0FF72A6B439F110A75C)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成酒店房卡Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/Ajw0Pod2RT6hJ35B9r3y0Q/zh-cn_image_0000002797993056.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2C4B8321E1844E1A905F0C942AF95F1FF2A5972BFAFFE26A8BAFCF68EAE5147)
