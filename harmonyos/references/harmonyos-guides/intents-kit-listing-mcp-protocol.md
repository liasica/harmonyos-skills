---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-kit-listing-mcp-protocol
title: MCP协议上架指导
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 意图框架上架配置指导 > MCP协议上架指导
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:57+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:243f91601f87d9b2f51e3656d00c151d729951c0b0131b8ce05ac85ec5ddc00c
---

## MCP注册配置操作步骤

1. 进入MCP配置操作入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择“管理中心 > 生态服务 > 智慧服务 > 小艺开放平台”，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/AkVIHyB1TMm7Qw0cuX12Og/zh-cn_image_0000002797993190.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=B98C68E0CCBCC6B96B228D8AB326E0A9C0ED1B9D68115F459A5D3CAEA2CFACD0)
   2. 点击“立即体验”按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/jXd_TUF9T12oQPpqqxv32A/zh-cn_image_0000002826633061.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC9E8EFCA09B65CB708E2BD351C48F3D5E0AF3A9D0BE2FB94C1859CABA29D105)
   3. 在资源库中点击“MCP”页签，即可到达MCP配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/2JfI_2wRQTmPwRmp_LjBRQ/zh-cn_image_0000002826513121.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E6DA16BB0E4EEB477BE06FF73E49492C5F2145E6588F9F46F41902DCEE2D987)
2. 新建MCP。

   1. 在资源库的“MCP”页签下，点击“新建MCP”按钮，创建一条MCP记录。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/CIc6raHYRnaL3aewFS7T3w/zh-cn_image_0000002798153120.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D128A8E08C7D2C7328492C4F2A5B883F9757AB74B24EB28BEA26ECA068043AA)
   2. 选择“标准注册方式”并填写基本信息，创建MCP。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/O3gymCddQ-K1dGXKpEWOBg/zh-cn_image_0000002797993192.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F1010636EF35B44A09158227FBD4A63B2F19C35348A70BE13B839E61BA50F84)

      * MCP名称：需唯一标识。
      * MCP描述：开发者自定义插件描述信息。
      * 分类：按业务场景选择。
      * MCP服务配置：填写MCP URL（服务器地址信息，不含鉴权信息）。
      * 认证信息配置：MCP的鉴权信息（选择Header/Query其中一种认证方式进行填写）。
      * 协议类型：开发者根据自身MCP的实现方式进行选择。
   3. 选择“外部平台导入”方式创建MCP的步骤，可参考[外部平台导入](../service/mcp-plugin-import-0000002493437678.md)章节。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/iLebwS8sRbWZmbsDiql-bw/zh-cn_image_0000002826633063.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=C165A91C0F67CDE371FBAE0994D2D73A30E823D892F136F33A495336AAAFC972)
3. 创建MCP后，切换至“插件信息”页签，编辑并保存MCP插件的基本信息。

   1. 编辑基本信息：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/fi7zQe9iSoqclwAItCT_DQ/zh-cn_image_0000002826513123.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=01217EE653EEDF682BF403B79FF80559552150D6408C8CECA921210CD4B1865B)

      * 开发者品牌：该信息是对外露出的品牌传播名（注意和企业账号，公司名称区别开）。
      * 图标：尺寸要求为192px\*192px；格式要求文件类型为png、jpg、jpeg任意一种；样式要求图标为方角图标且背景色不透明。
4. 工具检查：保存基本信息后，切换至"工具"页签。若基本信息配置无误，工具列表中会自动拉取出开发者该MCP下的所有工具信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/5n1TMQmMRX-_zyiK9SlIEQ/zh-cn_image_0000002798153122.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DE6E5DB5F916CE504970C0EC166A96D531C77802AB183FDA53CABB429035E95)

   出现工具列表：请点击“配置”，检查工具入参，参数是否重复或者缺失，参数类型是否正确。若一切无误，则配置成功。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/Ud-CZ_yTTTSPJxGQh0Yq9A/zh-cn_image_0000002797993194.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=334DC1C1AC657DA4EE45E858CA63310B23E95F86323932BA61BD5A70695AEC60)

   未出现工具列表：请等候几分钟重新进入，后台加载存在延时；如若重新进入后，仍未加载出工具信息，可能是插件的链接和鉴权信息配置错误。如果以上方法仍未解决您的问题，可以通过[在线工单系统](https://developer.huawei.com/consumer/cn/support/feedback/#/add/13?level2=111)与我们进行联系，提交后的工单可在开发者联盟“管理中心”的“开发者中心 > 我的客服”页面查看工单处理进展。
5. 审核：切换至“发布”页签，点击“提交审核”。

   1. 选择发布渠道，点击确定，提交审核。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/kG_Je3r2R7KU6f6Q9IrY0w/zh-cn_image_0000002826633065.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D9C5E2DFA3A8DB9B7F6B6B88E1F911B122A0E420F95C5F5C2FB9DC121819888)

      * 智能体：开发者上架MCP Server，仅供开发者自己开发的智能体来调用。发布后即可上架成功，无需人工审核。
      * 小艺对话：开发者上架MCP Server，可供开发者自己开发的智能体调用，也可供小艺App主对话调用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](intents-access-flow.md)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
      * 插件市场：开发者上架MCP server，可供开发者自己开发的智能体调用，也可供插件市场上其他的开发者发现和使用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](intents-access-flow.md)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
   2. 提交审核后，请耐心等待平台相关审核流程完成；审核完成后可在小艺开放平台内的[插件市场](https://developer.huawei.com/consumer/cn/hag/hagindex.html?isInFrame=true&lang=zh_CN#/agentHome/pluginShop)里找到您的工具。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/keuygoN5QoGJCu1-rSFO-g/zh-cn_image_0000002826513125.png?HW-CC-KV=V1&HW-CC-Date=20261201T092057Z&HW-CC-Expire=31536000000&HW-CC-Sign=14A8179ED7207AA0EE829048AD0EB9C1677ECCB2EB823A10405C4AC5767FF141)
