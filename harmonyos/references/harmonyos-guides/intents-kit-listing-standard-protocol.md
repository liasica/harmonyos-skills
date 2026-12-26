---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-kit-listing-standard-protocol
title: 意图标准协议上架指导
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 意图框架上架配置指导 > 意图标准协议上架指导
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:17+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:e7f961b158ef4ef5971b3645ee28657a7d06e65782e01a74c049e22075a741ba
---

该配置需开发者完成自测后，先将携有对应意图信息的App在AppGallery Connect（以下简称AGC）完成应用上架，具体操作步骤参见[应用开发准备](application-dev-overview.md)。

## 意图注册配置操作步骤

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择“管理中心 > 生态服务 > 智慧服务 > 小艺开放平台”，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/CTof1couTUG8p3bY4xHeGA/zh-cn_image_0000002843859211.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C5FBE46B9748360A17A0E432BBCB20AF49B56DB2603236F10D68702918384A4)
   2. 点击“立即体验”按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/aldjxsWBREmWNOVAxYoI2Q/zh-cn_image_0000002843779231.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=06EFDDAE49181B4FF00E3076B9F18AA48E9038DBBCB48BC702CB01C580D8FDCF)
   3. 在资源库中点击“意图框架”页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/j5RbDNDqQSOdTIlcsCZKYA/zh-cn_image_0000002815739440.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE2F4A3E5ACA8A863B50D303213C40D329CCEFBDFBECFF5949B994D7115BE29E)
2. 选择意图集：携有意图声明文件的应用在AGC**正式上架**后可**自动生成**一条草稿态的记录，记录中包含开发者在意图配置文件中声明的所有**端侧意图**。如果本次接入意图框架也涉及到使用**云侧意图**，则需要在意图集内手动进行云侧意图的配置（配置方式参考下文意图配置部分）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/uIlXyLP5SjWK7UucgPqSOg/zh-cn_image_0000002815579470.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=4785E66A7CC9232755FBEBAFC64E777ECABC798B182E810D65C807617B26A70F)
3. 基本信息编辑：点击对应的意图集记录的“编辑”按钮，进入基本信息编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/MVdGoJSiRRCbEF-tDT0v_A/zh-cn_image_0000002843859213.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=452582A5430576C370F14B0ACB199CC8B864D97B8AB3E5DB85F793924BE942F3)

   此处的版本号和版本描述为智慧分发配置的版本信息，用于开发者记录和识别智慧分发配置版本变更，与APP软件包版本无关，意图注册名称与APP名称保持一致。开发者补充完基本信息后点击“保存”即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/BOnx0zD0RYa8xBOkLCJTVw/zh-cn_image_0000002843779233.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=2175E16223021BC690D67225B46407EC6D5F153D984FA6B6D600616EA2FC634F)
4. 意图配置：切换至“意图”页签，点击“保存”会触发刷新，需检查接入特性所依赖的全量意图是否在此页面都已列出。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/t1apMhVkS4e150-kMyJsoQ/zh-cn_image_0000002815739442.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=093BAEC03F5137ECCEAF3EF4BA69534948288A93A5BF16EFAF58BD9679F98865)

   * 端侧意图：“端云类型”为端侧的意图，在APP软件包中定义，此处会自动呈现。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/vLewIS3gTBSb9nDjGYGwJA/zh-cn_image_0000002815579472.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE75B54B3AB1960D1C61B3924F71FDF2CA2C4064BD244CB134C0119B34A89487)
   * 云侧意图：“端云类型”为云侧的意图，需在此页面手动添加。可参照如下步骤配置：

     1. 点击“添加”，进行意图新增。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/CjnsfLRgT--RwZWPG78uQQ/zh-cn_image_0000002843859215.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=336FC19B03A9A2F986B2A03FA17E0040BA5352E853E50752EE606A687B38CC47)
     2. 选择云侧意图分类，搜索意图名称，勾选所需意图进行添加。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/xdAkULtyTm--qCigSN_AaQ/zh-cn_image_0000002843779235.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=59F373C59FADD2136C64D910396A07F585AB2B96B1EF386D699D6AE4FE62B771)
     3. 添加完成后，需录入接口信息配置，具体信息如下：

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/hP7G5ngUSo2ZqBSSwePEyQ/zh-cn_image_0000002815739444.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BEE30B3B5D7C11EF70F58354F5CAC52AAA633D7D666C5E2B27271ECB9C3B42E)

        + API：即开发者的URL地址信息，供华为侧服务器进行云侧意图调用。
        + 认证方式：如果涉及接口鉴权，则选择认证方式（例如AK/SK认证）并配置密钥信息；如果不涉及则选择不认证。
        + 个人数据授权：该信息是指华为侧服务器携带对应信息访问开发者服务器，当有个性化推荐诉求时需要填写，默认不填写；比如选中“用户授权的用户唯一标识”（即SID），则华为侧服务器访问开发者服务器时会携带SID，开发者服务器则可以识别用户返回个性化的数据用户推荐展示。
   * 如仍未全部列出，检查软件包中意图注册配置文件是否漏配，若漏配则在意图配置文件中补充配置，并重新在AGC进行应用上架/升级，完成后在小艺开放平台进行意图注册。
   * 如果提示声明意图不存在，开发者可以继续点击保存走完本次流程，但相应意图和关联特性不会生效；如需使该云侧意图生效，请按照[Intents Kit接入流程](intents-access-flow.md)中的能力申请步骤，表述意图使用的场景提交审核。审核成功后，根据审核成功的反馈提示，重新操作该意图的配置即可。
5. 检查完成：如果特性依赖的所有意图都已列出，检查意图名称、意图调用配置和意图共享配置等是否正确，正确则点击“保存”，进入下一步。
6. 选择“发布”页签，进入配置检查页面。点击“开始检查”，检查接入特性和其关联的意图是否正确。

   * 如果正确会同时生成特性以及abilityId，若开发者接入特性的方案涉及此参数（例如事件推荐场景），则意图共享中请求字段的abilityId参数需要填写当前界面的abilityId值。特性检查无误后，点击“提交审核”。
   * 若提示特性undefined，则说明华为意图框架后台未配置该特性。如需使该特性生效，请按照[Intents Kit接入流程](intents-access-flow.md)中的能力申请步骤，表述意图使用的场景提交审核。审核成功后，根据审核成功的反馈提示，重新操作该特性的配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/JbkAqSwWSHC-uEa42hTrhg/zh-cn_image_0000002815579474.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F8D8F9C84A080791376FA9DC1F765ABE3D12B13BB26B3D44BF8EBF377936BED)
7. 审核：提交审核后，该条记录状态变为“上架审核中”，一般审核周期为3-5个工作日，审核通过后状态变为“已上架”，至此意图标准协议上架配置已完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/KRXuEbJRSK2RBvcAHE06Zg/zh-cn_image_0000002843859217.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=51342AD3A98CC285390659E0A9CB96F0A9B6D652E5FC0F1BCE4167B25D078E75)
8. 若开发者后续有新意图上架，可在同一条意图记录上进行编辑后提交，操作流程同上述步骤，未提交审核不影响已经注册的意图。
