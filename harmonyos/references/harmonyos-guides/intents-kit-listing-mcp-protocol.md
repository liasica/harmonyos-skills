---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-kit-listing-mcp-protocol
title: MCP协议上架指导
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 意图框架上架配置指导 > MCP协议上架指导
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:17+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:85c4144e2833f949a1d40de82a2c7dde01320d21a53ebacd7b85f9257d3df441
---

## MCP注册配置操作步骤

1. 进入MCP配置操作入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择“管理中心 > 生态服务 > 智慧服务 > 小艺开放平台”，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/179OGd81Td-i8D0uUuhECg/zh-cn_image_0000002843779237.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=8389EE26F8AA2C7D3D438EB68894EB97FC79B121617EB70AE0365E65F083241E)
   2. 点击“立即体验”按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/aAHR2WBTSg6b0tEx5glflw/zh-cn_image_0000002815739446.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=913B7F81862113D9718E007908E6A50B4E8D0F177B446B19E928F25C2A5A053F)
   3. 在资源库中点击“MCP”页签，即可到达MCP配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/F7JcJWnFScaN8FsQXpKThA/zh-cn_image_0000002815579476.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=81F0F3BDB096FB13770E0BDFE65253CE0636E79BD3A8F360A03CEEB831454238)
2. 新建MCP。

   1. 在资源库的“MCP”页签下，点击“新建MCP”按钮，创建一条MCP记录。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/_OLW6r7UQVuww7oiKqd7pA/zh-cn_image_0000002843859219.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=F616ED8C7EF32AFE2B4092D47517EEA71A4A2D6C80E4B2B5C9B5E58706449797)
   2. 选择“标准注册方式”并填写基本信息，创建MCP。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/Mn6BYczfTImeVx5Yky0Xvw/zh-cn_image_0000002843779239.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2E4EA52DFC07484DCA48C16DAFAA490857E4E6F85B45856C2146F326B9E7F4D)

      * MCP名称：需唯一标识。
      * MCP描述：开发者自定义插件描述信息。
      * 分类：按业务场景选择。
      * MCP服务配置：填写MCP URL（服务器地址信息，不含鉴权信息）。
      * 认证信息配置：MCP的鉴权信息（选择Header/Query其中一种认证方式进行填写）。
      * 协议类型：开发者根据自身MCP的实现方式进行选择。
   3. 选择“外部平台导入”方式创建MCP的步骤，可参考[外部平台导入](../doccenter-celia/mcp-plugin-import-0000002733287124.md)章节。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/_deZ4TwNRYqREPirPqUegg/zh-cn_image_0000002815739448.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=07D4FA87B4D7FF4FC68ACABE5EDCFDC98F63A1CF406FF7EA9186CDFC93095E40)
3. 创建MCP后，切换至“插件信息”页签，编辑并保存MCP插件的基本信息。

   1. 编辑基本信息：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/itPxI-D0SHOmHgYfcRxCyg/zh-cn_image_0000002815579478.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F9EE7E9A041FB0884BE9D7373FD157B0E2BD5E3A1C8C0CDDE53004FD66FDAF1)

      * 开发者品牌：该信息是对外露出的品牌传播名（注意和企业账号，公司名称区别开）。
      * 图标：尺寸要求为192px\*192px；格式要求文件类型为png、jpg、jpeg任意一种；样式要求图标为方角图标且背景色不透明。
4. 工具检查：保存基本信息后，切换至"工具"页签。若基本信息配置无误，工具列表中会自动拉取出开发者该MCP下的所有工具信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/6fYUlXjjQE2jPsMTruI0Hg/zh-cn_image_0000002843859221.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=F98C97CC65E95115C7DD0C3C446FDE73AC7DD0AF65D2270DA3E998FAFC869B36)

   出现工具列表：请点击“配置”，检查工具入参，参数是否重复或者缺失，参数类型是否正确。若一切无误，则配置成功。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/agp0H-aNSTmV9gWM7A2lOQ/zh-cn_image_0000002843779241.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=F66D0BA8F6AE4E836006AB599766C1C2CEE260BAA9BB5C68FCAA5219F0CC3F0B)

   未出现工具列表：请等候几分钟重新进入，后台加载存在延时；如若重新进入后，仍未加载出工具信息，可能是插件的链接和鉴权信息配置错误。如果以上方法仍未解决您的问题，可以通过[在线工单系统](https://developer.huawei.com/consumer/cn/support/feedback/#/add/13?level2=111)与我们进行联系，提交后的工单可在开发者联盟“管理中心”的“开发者中心 > 我的客服”页面查看工单处理进展。
5. 审核：切换至“发布”页签，点击“提交审核”。

   1. 选择发布渠道，点击确定，提交审核。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/cvKQFEMxQ7eIR2mkdmJdIg/zh-cn_image_0000002815739450.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF25315C643CE101792A33FD756352587251979FB69E88D3478ECA95A4E213F5)

      * 智能体：开发者上架MCP Server，仅供开发者自己开发的智能体来调用。发布后即可上架成功，无需人工审核。
      * 小艺对话：开发者上架MCP Server，可供开发者自己开发的智能体调用，也可供小艺App主对话调用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](intents-access-flow.md)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
      * 插件市场：开发者上架MCP server，可供开发者自己开发的智能体调用，也可供插件市场上其他的开发者发现和使用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](intents-access-flow.md)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
   2. 提交审核后，请耐心等待平台相关审核流程完成；审核完成后可在小艺开放平台内的[插件市场](https://developer.huawei.com/consumer/cn/hag/hagindex.html?isInFrame=true&lang=zh_CN#/agentHome/pluginShop)里找到您的工具。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/nIWp1JjCQqOINpmRA8cR0Q/zh-cn_image_0000002815579480.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD94944CE4F0FBD19D3076DD1A055DDA4AF7086013B87FB6B4A2F6CDC9F7D906)
