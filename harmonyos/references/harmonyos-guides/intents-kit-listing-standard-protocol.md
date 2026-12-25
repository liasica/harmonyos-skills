---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-kit-listing-standard-protocol
title: 意图标准协议上架指导
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 意图框架上架配置指导 > 意图标准协议上架指导
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:50+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:1960657449c08a0deeb0762b46f8efa80a9d4ad83638bbedf0cdf34626364732
---

该配置需开发者完成自测后，先将携有对应意图信息的App在AppGallery Connect（以下简称AGC）完成应用上架，具体操作步骤参见[应用开发准备](application-dev-overview.md)。

## 意图注册配置操作步骤

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择“管理中心 > 生态服务 > 智慧服务 > 小艺开放平台”，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/KPggqkCqRgms4jlxs238oA/zh-cn_image_0000002812746492.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0C11EF4B626FCAB957EFE19BCAC1109C0CE294FD6D593B19207834DC1D28307)
   2. 点击“立即体验”按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/rFpC4R9xQK2cn_l4o2y6sg/zh-cn_image_0000002840746333.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCF52E1C860F6FEC058392A37F994458A006C4D6EBD9D522F3D4509B8A70FC40)
   3. 在资源库中点击“意图框架”页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/dv_eZLEdRdSh4sq10eovFQ/zh-cn_image_0000002840626343.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=4481017EF52C59BF68A810B968CFFB1253BA474E0B32126BBF85DAD3830E383D)
2. 选择意图集：携有意图声明文件的应用在AGC**正式上架**后可**自动生成**一条草稿态的记录，记录中包含开发者在意图配置文件中声明的所有**端侧意图**。如果本次接入意图框架也涉及到使用**云侧意图**，则需要在意图集内手动进行云侧意图的配置（配置方式参考下文意图配置部分）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/TytOJCIDSc2qCwoS47w8NA/zh-cn_image_0000002812586488.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1565893DB56CBAED18C38533148BAE717E0761B1AC05E15053F72F81E3B56D9)
3. 基本信息编辑：点击对应的意图集记录的“编辑”按钮，进入基本信息编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/uuhcVi_tTICJybANoUufOw/zh-cn_image_0000002812746494.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBAD0F282CE6B4C82A55900803530699507017F6CCEF413E167BB15E2E15721C)

   此处的版本号和版本描述为智慧分发配置的版本信息，用于开发者记录和识别智慧分发配置版本变更，与APP软件包版本无关，意图注册名称与APP名称保持一致。开发者补充完基本信息后点击“保存”即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/fEDTN1QdQ4e_S0h05PCjag/zh-cn_image_0000002840746335.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=A06D7F96B99ACAC3D10E654355983936FC51181FA99BF387EB4FDF0682DE2C1C)
4. 意图配置：切换至“意图”页签，点击“保存”会触发刷新，需检查接入特性所依赖的全量意图是否在此页面都已列出。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/LQvZYS40TDKAIa5Y3jnWXA/zh-cn_image_0000002840626345.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BFA76F73B056459654C0D8874F779E9ADA5AFB925B384288BA8765D9E687EF0)

   * 端侧意图：“端云类型”为端侧的意图，在APP软件包中定义，此处会自动呈现。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/4PoAqNUaSFCbpuyia1n3Ow/zh-cn_image_0000002812586490.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7112F4D2D4C1A1EC48F3A3FC73C12E2DFFE0091081328300DA7A0C312EF626F)
   * 云侧意图：“端云类型”为云侧的意图，需在此页面手动添加。可参照如下步骤配置：

     1. 点击“添加”，进行意图新增。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/SEp0pAPAQdi6107rlEL_6w/zh-cn_image_0000002812746496.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE71D927C89F7B452831C72ECDF3BAAD56F2A05EBC219B29985AFB4C884717B0)
     2. 选择云侧意图分类，搜索意图名称，勾选所需意图进行添加。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/3ly4e-cxQNijQesrDqR6Bw/zh-cn_image_0000002840746337.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D27D31CD2F7F3B1DB277A70B683AFAB0908FC1DB3F5E74C4F56BE446E387BB8)
     3. 添加完成后，需录入接口信息配置，具体信息如下：

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/phUf8T4VQaSGT8R4mO8DLw/zh-cn_image_0000002840626347.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECD627C7E0038BF1C4E3EB3B146283811CEE20F1A7021FBFB1AC7D846C6D0E4F)

        + API：即开发者的URL地址信息，供华为侧服务器进行云侧意图调用。
        + 认证方式：如果涉及接口鉴权，则选择认证方式（例如AK/SK认证）并配置密钥信息；如果不涉及则选择不认证。
        + 个人数据授权：该信息是指华为侧服务器携带对应信息访问开发者服务器，当有个性化推荐诉求时需要填写，默认不填写；比如选中“用户授权的用户唯一标识”（即SID），则华为侧服务器访问开发者服务器时会携带SID，开发者服务器则可以识别用户返回个性化的数据用户推荐展示。
   * 如仍未全部列出，检查软件包中意图注册配置文件是否漏配，若漏配则在意图配置文件中补充配置，并重新在AGC进行应用上架/升级，完成后在小艺开放平台进行意图注册。
   * 如果提示声明意图不存在，开发者可以继续点击保存走完本次流程，但相应意图和关联特性不会生效；如需使该云侧意图生效，请按照[Intents Kit接入流程](intents-access-flow.md)中的能力申请步骤，表述意图使用的场景提交审核。审核成功后，根据审核成功的反馈提示，重新操作该意图的配置即可。
5. 检查完成：如果特性依赖的所有意图都已列出，检查意图名称、意图调用配置和意图共享配置等是否正确，正确则点击“保存”，进入下一步。
6. 选择“发布”页签，进入配置检查页面。点击“开始检查”，检查接入特性和其关联的意图是否正确。

   * 如果正确会同时生成特性以及abilityId，若开发者接入特性的方案涉及此参数（例如事件推荐场景），则意图共享中请求字段的abilityId参数需要填写当前界面的abilityId值。特性检查无误后，点击“提交审核”。
   * 若提示特性undefined，则说明华为意图框架后台未配置该特性。如需使该特性生效，请按照[Intents Kit接入流程](intents-access-flow.md)中的能力申请步骤，表述意图使用的场景提交审核。审核成功后，根据审核成功的反馈提示，重新操作该特性的配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/YkVj5bgUSz6BNzG6UliDew/zh-cn_image_0000002812586492.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=08AFDAF9D3045988B3FEB30DFA413C9B0BFBE024C0630623D0CAE7E6C6DBB657)
7. 审核：提交审核后，该条记录状态变为“上架审核中”，一般审核周期为3-5个工作日，审核通过后状态变为“已上架”，至此意图标准协议上架配置已完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/Ra3c8wSNTj6dasi6doG92w/zh-cn_image_0000002812746498.png?HW-CC-KV=V1&HW-CC-Date=20261225T000050Z&HW-CC-Expire=31536000000&HW-CC-Sign=708B366961B97072AFDAD1ABB847E53D43D6B779508F270D2D70E1B382F8EF3D)
8. 若开发者后续有新意图上架，可在同一条意图记录上进行编辑后提交，操作流程同上述步骤，未提交审核不影响已经注册的意图。
