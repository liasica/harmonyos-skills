---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-member-prepare
title: 开发准备
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 会员卡 > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:44+08:00
doc_updated_at: 2026-09-24
content_hash: sha256:31e196fd21a13cae04ff200e3c07c1846d8a666fafaa081762b8fa58c731df50
---

## 创建Wallet Kit服务

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/zAQY0Is6TpK0h9Tx68suGg/zh-cn_image_0000002812746346.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0B6C387DFCF36FC11DCF9E3D9FB1CAEF1782D5157CD91CDA511F1A5C2AA21BA)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/oEzYL7SnTi--O1JKWGnKUA/zh-cn_image_0000002840746189.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=F83984E2278D3CF6101C8D65281F6830F8D0494DA9101B4528E7E154EAB442AC)
3. 选择“钱包服务”，点击“申请服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/X5uEtCbyTGOvckVw4S018w/zh-cn_image_0000002840746191.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA35DB8E7ED671E84232B204E09B841ADEF87F81D153E197C337F696AF584C5A)
4. 点击“点击申请”，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/hmcEWxDVQvKNky5ve9xw5A/zh-cn_image_0000002840626201.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A2707BFF1837F50CCC44820334EAC2C0515D7EE6222C5B39909BE3BB1B5F8E8)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/_mEEfK4USZitm7sw_ZgiFg/zh-cn_image_0000002840746201.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=98886E8F60144C6D565E8AECC7E7435C0072A76015BDEEF60398B882967B8280)
5. 配置Wallet Kit服务参数：服务类型选择卡，服务子类型选择会员卡，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/hGAIXbChR3uO0NchT7kzEQ/zh-cn_image_0000002840626211.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=6754D13F07071ABF3B0DAF6FE01D740A8BBC8D55FF335A9E6E26351F306ECEA2)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/MDmrpCLhSbOyf5AdFM_-BQ/zh-cn_image_0000002840626219.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8F3DC8B19401ED8F5B26D57563AD3B6F5B9873C7362492F13EBA95095ED8CE5)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/l7fqCSfgTr673boq0seIFQ/zh-cn_image_0000002812586364.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D1BED0963DB22202762789FF24E379D05820F592781676995C0988D0769936D)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   个性化信息配置：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/f2UA8KLESd2J9eb5mZBJow/zh-cn_image_0000002812746370.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3A56AE205BB6925CFB3D88366FC0F51319402F27D795D98CC7FE18CD67458D3)

   | **参数** | **说明** |
   | --- | --- |
   | 是否展示前缀 | 是否需要展示个性化字段的前缀（如：“号码：8888”），如需展示，可以自定义前缀名称，勾选字段后可预览效果。 |
   | 文字颜色 | 个性化字体颜色，可以用左边的选色版选色也可以自己编辑要求6位十六进制色值，以#开头，建议用默认值#ffffff。 |
   | 文字位置 | 用于控制个性化信息在卡面展示的位置，有靠近底部和居中两种位置选择。 |
   | 字段位置 | 按需勾选需要的字段，按需配置前缀值（如果勾选展示前缀），文字大小（建议默认值14），填写示例值，右边可以看到预览效果。 |

   功能区配置：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/NBIH9HXeSwKMCM5VgWCFkA/zh-cn_image_0000002840746211.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9B9B8A132E29D567100CF02E3D21D004B8E78DD3377585F552A6441031AC4FF)

   | **参数** | **说明** |
   | --- | --- |
   | 卡片信息 | 用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。 |
   | 删除 | 用于控制钱包内删卡。 |

   运营区配置：可以按需配置服务菜单（最多支持5个），是否提供使用记录查看链接，选择后按照提示配置即可，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/iHD7AUQDTvCcbz0ASn3YWw/zh-cn_image_0000002840626221.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD6372BEEBF0C0DD552A3BEB8471971AAE74A58A5600EFB3582B4F9B8A607063)

   | **参数** | **说明** |
   | --- | --- |
   | 服务菜单 | 用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。 |
   | 是否提供使用记录查看链接 | 用于控制详情页的运营区是否展示使用记录。 |
   | 是否提供华为服务号入口 | 控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。 |

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/dmwOcen3Saa0h6IJrQUMNg/zh-cn_image_0000002812586366.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6E41F759757F38D31F44C303AE32F17C04FD0946131C3F31CA15ADD75997AA2)
9. 提交前进行信息核对及预览，确认无误后，点击“提交”完成会员卡Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/Exk-xZsQRpmlmX9K_RkqLQ/zh-cn_image_0000002840746205.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=23F67D4BD54EE8938D621289A0C8FE17540595301BE33E97AE8005067CF11C26)
