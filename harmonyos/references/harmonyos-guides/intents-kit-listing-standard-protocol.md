---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-kit-listing-standard-protocol
title: 意图标准协议上架指导
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 意图框架上架配置指导 > 意图标准协议上架指导
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:29+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:6cc9dd48704847a76826b03cf33b2c7066b39dd8d2e093c14cbe968168234ede
---

该配置需开发者完成自测后，先将携有对应意图信息的App在AppGallery Connect（以下简称AGC）完成应用上架，具体操作步骤参见[应用开发准备](application-dev-overview.md)。

## 意图注册配置操作步骤

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择“管理中心 > 生态服务 > 智慧服务 > 小艺开放平台”，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/22crU79ERLmqn2ua5n1_0g/zh-cn_image_0000002834466557.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=20E5DA2EAEC4BA9BC6A5A4FBE4147D5004DFE6BEF0DC5927B73CA9406C82ED37)
   2. 点击“立即体验”按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/skpYjidoT3eABWRvKp6l8w/zh-cn_image_0000002806146804.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=B55508F938CEBC310CAF6211A35B04E319F4CAAC85FE989038B2897E99B824AB)
   3. 在资源库中点击“意图框架”页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/q8ihZacoR_evTbUj1RMkHw/zh-cn_image_0000002834386565.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=72994BD8C4CB6B4B7BF77760B511FFF3ED3566C97A44CFE4BBFE7BB517702EE0)
2. 选择意图集：携有意图声明文件的应用在AGC**正式上架**后可**自动生成**一条草稿态的记录，记录中包含开发者在意图配置文件中声明的所有**端侧意图**。如果本次接入意图框架也涉及到使用**云侧意图**，则需要在意图集内手动进行云侧意图的配置（配置方式参考下文意图配置部分）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/bmvfCDuCS666YKGAEdyg0w/zh-cn_image_0000002805986876.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=12C61742580C32B407245B07AD9930D94050E3B6C59597B85E74A8FC6734D455)
3. 基本信息编辑：点击对应的意图集记录的“编辑”按钮，进入基本信息编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/sRab0BRdRViDap7l3BD_gQ/zh-cn_image_0000002834466559.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=166B44F7D4102289ED35284DF37E3F0BF72410BC2E3379DB1E8505EC15CE8C6D)

   此处的版本号和版本描述为智慧分发配置的版本信息，用于开发者记录和识别智慧分发配置版本变更，与APP软件包版本无关，意图注册名称与APP名称保持一致。开发者补充完基本信息后点击“保存”即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/pT7juD9wSm6OAJlLCGP_yA/zh-cn_image_0000002806146806.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=903783ED126ABCAF1E40BDB2BF394CB56597CCC8CA9BD8994495D292D3E9E9F9)
4. 意图配置：切换至“意图”页签，点击“保存”会触发刷新，需检查接入特性所依赖的全量意图是否在此页面都已列出。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/0M7vsdF3Qna99XPkLqpmjA/zh-cn_image_0000002834386567.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AB7A0FC18C5D863F8B94ADB061F0A4AC291ADBB062D9D5A7E778464E8D156D4)

   * 端侧意图：“端云类型”为端侧的意图，在APP软件包中定义，此处会自动呈现。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/I8aBvmUGQCiA6x7lROBn2w/zh-cn_image_0000002805986878.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BA2F67620B980BC729CC3D85A1EF901DFD67ACE26BF9693814CA63B9325C7C6)
   * 云侧意图：“端云类型”为云侧的意图，需在此页面手动添加。可参照如下步骤配置：

     1. 点击“添加”，进行意图新增。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/ngU75QxyRdqXAT4f9_nwHQ/zh-cn_image_0000002834466561.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFC21FE97FFA703B03B7D63ADEC9FDD8DB8F579F176A3C161C210E9E63437EA7)
     2. 选择云侧意图分类，搜索意图名称，勾选所需意图进行添加。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/YbZDnOFCQgiuGai39drQxg/zh-cn_image_0000002806146808.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=010C3F06C31267FE95E05C013B51B7CC1BEDC82AB68ABE94C1BA03983ACB0577)
     3. 添加完成后，需录入接口信息配置，具体信息如下：

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/67kdn0EZRTSTvq0xSG9HEg/zh-cn_image_0000002834386569.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BEECE5C8720346F8FE3D60FD8F019A4242324C3DA2DE913C52FB34CB3AF49EC)

        + API：即开发者的URL地址信息，供华为侧服务器进行云侧意图调用。
        + 认证方式：如果涉及接口鉴权，则选择认证方式（例如AK/SK认证）并配置密钥信息；如果不涉及则选择不认证。
        + 个人数据授权：该信息是指华为侧服务器携带对应信息访问开发者服务器，当有个性化推荐诉求时需要填写，默认不填写；比如选中“用户授权的用户唯一标识”（即SID），则华为侧服务器访问开发者服务器时会携带SID，开发者服务器则可以识别用户返回个性化的数据用户推荐展示。
   * 如仍未全部列出，检查软件包中意图注册配置文件是否漏配，若漏配则在意图配置文件中补充配置，并重新在AGC进行应用上架/升级，完成后在小艺开放平台进行意图注册。
   * 如果提示声明意图不存在，开发者可以继续点击保存走完本次流程，但相应意图和关联特性不会生效；如需使该云侧意图生效，请按照[Intents Kit接入流程](intents-access-flow.md)中的能力申请步骤，表述意图使用的场景提交审核。审核成功后，根据审核成功的反馈提示，重新操作该意图的配置即可。
5. 检查完成：如果特性依赖的所有意图都已列出，检查意图名称、意图调用配置和意图共享配置等是否正确，正确则点击“保存”，进入下一步。
6. 选择“发布”页签，进入配置检查页面。点击“开始检查”，检查接入特性和其关联的意图是否正确。

   * 如果正确会同时生成特性以及abilityId，若开发者接入特性的方案涉及此参数（例如事件推荐场景），则意图共享中请求字段的abilityId参数需要填写当前界面的abilityId值。特性检查无误后，点击“提交审核”。
   * 若提示特性undefined，则说明华为意图框架后台未配置该特性。如需使该特性生效，请按照[Intents Kit接入流程](intents-access-flow.md)中的能力申请步骤，表述意图使用的场景提交审核。审核成功后，根据审核成功的反馈提示，重新操作该特性的配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/JJvdVmzWTWGXLvK84s1RyA/zh-cn_image_0000002805986880.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1FF9CC776650781458845173F6CA4D717C6D9541773C4152C45FED8ACD7F528)
7. 审核：提交审核后，该条记录状态变为“上架审核中”，一般审核周期为3-5个工作日，审核通过后状态变为“已上架”，至此意图标准协议上架配置已完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/X4qxpBxNTWGmNiTV2ec3zw/zh-cn_image_0000002834466563.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=533B4973BD6D9F1A370C8396CA287424772FED55BC3A92F3BB5D36E3C61991BB)
8. 若开发者后续有新意图上架，可在同一条意图记录上进行编辑后提交，操作流程同上述步骤，未提交审核不影响已经注册的意图。
