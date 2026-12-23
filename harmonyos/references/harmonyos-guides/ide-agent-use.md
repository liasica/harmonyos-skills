---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-use
title: 自定义智能体（Agent）配置和调用
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 自定义智能体（Agent）配置和调用
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:51+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:392ea9276ba71d7b34411e8fac26f0c544a01571ad831548d6090f4cf8d615ee
---

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持用户添加模型和自定义Agent，增强AI问答能力，提升AI辅助编程和分析能力。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始，支持智能体切换模型和配置三方模型。

## Agent配置

1. 可以通过如下两种方式进入Agent配置页面。
   * 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/H10hKcULQc6Ck2OMGykvLg/zh-cn_image_0000002810592266.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=85669DC2C631B2B29CCAE064A82579FA07E93C267CB9ABB977609BA0DF7EFFAC "单击放大")按钮或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/i2hKT9bATryPViIisUrrqg/zh-cn_image_0000002810432272.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=59E96E9192EEFB08049FD40ACB927AB786CEE3D73C03617570C63A9F0E66ECC1)按钮，选择**Agent**。
   * 在输入框左下角下拉框选择**Create Agent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/xZook6OUQqCKZs08KW2Rqw/zh-cn_image_0000002838592185.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=670108B8AD7546C0D6685CFADE23172B4ADAC2AB687D4F28DAB9CD9A35D4B738 "单击放大")
2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/0cCt9COJRrSQktqkdx6sXA/zh-cn_image_0000002838592191.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBC9FB67332751B30F89EE3F03ACDE6E96A2E28A2841303653FB30A2D61090F0 "单击放大")按钮，填写自定义Agent的相关信息。点击**Add**，将创建自定义Agent。
   * **Name**：必填，自定义Agent的名称。
   * **Prompt Description**：可选，自定义Agent的提示词。
   * **MCP Tools**：可选，添加MCP工具，具体请参考[MCP配置](ide-agent-mcp.md)。
   * **Built-in Tools**：可选，内置工具，包含File Manager、Terminal、Compile and Build、Web Rag、To Do、Skill、UI Verification，默认开启。

     | 工具名称 | 说明 |
     | --- | --- |
     | File Manager | DevEco Studio 6.0.2 Beta1新增。开启后，支持读写本地的代码文件。 |
     | Terminal | DevEco Studio 6.0.2 Beta1新增。开启后，在CodeGenie对话框执行命令时可自动拉起Terminal终端。 |
     | Compile and Build | DevEco Studio 6.0.2 Beta1新增。开启后，支持编译与构建项目。 |
     | Web Rag | DevEco Studio 6.1.0 Beta2新增。开启后，支持在问答过程中检索鸿蒙相关的资料，提升答复准确性。 |
     | To Do | DevEco Studio 6.0.2 Release（6.0.2.646）新增。开启后，支持把一个复杂任务拆解成多步执行，帮助CodeGenie聚焦任务，避免遗忘任务，提升答复准确性。 |
     | Skill | DevEco Studio 6.1.0 Release（6.1.0.830）新增。开启后，支持在自定义智能体中使用配置的Skill。 |
     | UI Verification | 26.0.0 Beta1新增。开启后，支持通过自然语言描述测试步骤，自动在HarmonyOS设备上执行UI操作并验证结果。  从26.0.0 Beta2版本开始，支持折叠、展开特性，适用于双折叠/阔折叠/三折叠的模拟器；以及支持动态效果分析（如视频是否正常播放、是否出现弹窗）。 |
   * **Select Model**：必填，选择需要使用的模型，具体请参考[模型（Model）配置](ide-agent-model.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/zh2JoqrGQTCbrIcWImnomg/zh-cn_image_0000002810432278.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=E171A0DAC8FE846944E9747A446CDA8BF0373AA7D643DF4C4AE1692F329304AD "单击放大")
3. 在**All Agents**下展示所有智能体。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/Qx4upIcRSHW52LyUbKBx-w/zh-cn_image_0000002838592183.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DE8A0B9E2C90BAF9AB3A461BB78F62E15B1C66644CB6B669C859868AC1DC59D)
4. 设置自动执行开关和白名单列表。
   * **Auto Run**：DevEco Studio 6.0.2 Beta1新增，内置工具（命令行工具除外）和MCP工具被调用过程中，自动执行的开启开关。开启时，工具被调用可自动执行和输出内容；关闭时，工具被调用需开发者授权。默认关闭。
   * **AllowList**：DevEco Studio 6.0.2 Beta1新增，白名单列表，开启Auto Run后，白名单中的命令同样会自动执行。点击**Enter Command**中输入命令，点击**Add**可将命令添加至白名单列表；点击命令后×，可将命令从白名单列表中删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/_9qXqqZbRuS1VLw_mRUkDw/zh-cn_image_0000002810432276.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=992B756B064F0C33B75DC9DF31BA8D2B25A8B9CE267BF509FFDA2C579335B245 "单击放大")
5. 选择自定义智能体后，开发者可以切换模型，包括内置模型/默认模型（deepseek-v4-flash、glm-5.2）和三方模型（如deepseek-v4-pro）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/w8PzeYzMTPOAUTRObFxl9g/zh-cn_image_0000002810592270.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1B55949EB1B15A29ADA1FA06909AC881ED878B4A8B1A53582A47E81DF2C91FF)
6. 点击置灰的三方模型会跳转到Service Provider配置界面（如**deepseek-chat**），填写**API Key**字段即可添加模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/FwHYrMpFQ5yzAx9EAZKSHw/zh-cn_image_0000002810432270.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=78E514BB7BB0547C7F5EC653052CB144E6EF3D3C4FCFB39F3468067614C54736 "单击放大")

## Agent调用

1. Agent配置完成后，可以通过如下两种方式开启调用：
   * 在对话区域输入"/"调出命令，选择自定义的Agent（如**figma2code**）。从DevEco Studio 6.1.0 Beta2开始不支持。
   * 在输入框左下角HarmonyOS Ask处下拉框中选择自定义的Agent（如**figma2code**）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/7vtlG6oeSf6jgQ20Aay8kg/zh-cn_image_0000002810592274.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DC84A73BBB34FBCE9A3C3F405A8B393F0C713B69B3FA42A1A87360803F27EE4)
2. 选择自定义Agent后，在右侧可以切换模型，默认使用配置Agent时添加的模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/kscwQcsyQAiGZDtTN22Z2g/zh-cn_image_0000002838712199.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=99CC9DD15FBEB9FA4E3EC99D167D5D3241983666624BBD5FFF5322E1EAFB13DE)
3. 根据业务需要，进行智能问答、代码生成、代码智能解读等，CodeGenie将会调用自定义Agent和选择的模型生成内容。
