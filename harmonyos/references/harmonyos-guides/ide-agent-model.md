---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-model
title: 模型（Model）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 模型（Model）配置
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:45+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:2131e6f7ab1ed95af5c3b3389c5d456ca5f9775bfa2179f3347c86a7ab58cc4c
---

CodeGenie支持通过Gemini-API和OpenAI-API协议接入第三方模型，为自定义Agent提供多样化的模型选择。

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持通过OpenAI-API协议接入第三方模型。

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持通过Gemini-API协议接入第三方模型，以及新增Built-in Models内置模型。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始， 支持通过服务提供商接入三方模型，URL接入时支持使用Ollama协议的三方模型。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/bdo9mZsXSwu2BJtOCfOVtg/zh-cn_image_0000002792863202.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=0547CB4290B776064A8666FA0E4CA77B1513FCA077C1B11720E2E3F14D6191B5 "单击放大")按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/hxInUbg-S8C8Obl_w57O8Q/zh-cn_image_0000002792863214.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7BF126CE1764DC2E94B259F3A7112C4D20AC93FAAFF215873B745219EFAA08A)按钮，选择**Model**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/a0LR1va1RFGnHvjMoikPCA/zh-cn_image_0000002792863208.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4D715950565CB4B98BCDACAD4D7621844385697E551682277C8183D28936EBB "单击放大")
2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/spr7l6jKSdCAXaQY7fezyw/zh-cn_image_0000002821743123.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=C01F9624C2ACBB9BDC653E82E9453EA83BB8BF5E2B965FFA4F4EF9D5FC243D6B "单击放大")按钮添加模型，当前支持通过Service Provider（服务提供商）和URL两种方式添加，推荐使用Service Provider方式。
   * 通过服务提供商添加。CodeGenie已预置主流模型服务商的配置信息，填写API Key即可快速接入。

     填写**Name**、**Provider**、**API Key**、**Model**字段后，点击**Add**，校验成功后模型将被添加到列表中。
     + **Name**：模型名称。
     + **Provider**：模型的提供商，可选项包括OpenAI、Gemini、DeepSeek、Alibaba Cloud、Z.ai。
     + **API Key**：模型的访问密钥，在提供商网站申请。
     + **Model**：模型的标识。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/2Foip8HaQk6vR5Ird5-hiA/zh-cn_image_0000002821743115.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D544231DFAA756ADD822C5FE628BCCCE6061CE3CB5AA4D1D44DF53D79FDD109 "单击放大")

     不同Service Provider的API Key和支持的模型如下：

     | Provider | API Key获取地址 | Model示例 |
     | --- | --- | --- |
     | OpenAI | https://platform.openai.com/api-keys | gpt-5.3-codex、gpt-5.4、gpt-5.5、gpt-5.6 |
     | Gemini | https://aistudio.google.com/apikey | gemini-3-pro-preview、gemini-3-flash-preview、gemini-3-pro-image-preview |
     | DeepSeek | https://platform.deepseek.com | deepseek-v4-pro |
     | Alibaba Cloud | https://dashscope.console.aliyun.com | qwen3-coder-plus |
     | Z.ai | https://open.bigmodel.cn | glm-5 |
   * 通过URL添加。

     填写**Name**、**Protocol**、**Url**、**API Key**、**Model**字段后，点击**Add**，校验成功后模型将被添加到列表中。
     + **Name**：模型名称。
     + **Url**：模型的访问地址。
     + **Protocol**：模型的协议，可选项包括OpenAI、Gemini、Ollama。
     + **API Key**：模型的访问密钥，在提供商网站申请。
     + **Model**：模型的标识。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/Domy3Tc4RRGjlCesA9tVqw/zh-cn_image_0000002792863206.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5ED6A68A0CB60AB146670A9A89CAC491CC2227C1C04FA34291B732DA0D9E89F "单击放大")

     **说明** 

     配置说明、URL配置示例等内容请参考[通过URL添加模型](ide-agent-model.md#section1684210554158)。
3. 在**All Models**下展示所有添加成功的模型，Built-in Models为内置模型，Custom Models为三方模型（自定义模型）。将鼠标悬浮在三方模型上会显示两个操作按钮：编辑、删除，方便开发者管理三方模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/2I-9ISrSSSC5nTVP3KIaHw/zh-cn_image_0000002821743117.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E9BAA081D7665159432CD352CA3A04993623AB0386F67C05D9918341DF99D4B)

## 附录

### 通过URL添加模型

**约束与限制**

* 暂不支持开启深度思考（Deep Thinking）功能和多模态图片处理功能。

**配置说明**

* 代理配置：为了避免代理问题造成的请求超时，将内网模型服务域名添加到[HTTP代理的No proxy for](ide-environment-config.md#section10369436568)中。
* URL：填写URL时，若URL中包含"/chat/completions"后缀，请删除该部分，CodeGenie在请求时会自动拼接。示例如下：
  + 原URL： https://api.deepseek.com/chat/completions
  + 填写为： https://api.deepseek.com
* API Key：填写模型的访问密钥时不需要添加"Bearer"前缀。示例如下：
  + 原API Key：Bearer sk-f9e98c\*\*\*\*\*\*8
  + 填写为：sk-f9e98c\*\*\*\*\*\*8

**配置示例**

* 添加本地Ollama部署的模型

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/nue7F82fSxWo0JHDIt0PVw/zh-cn_image_0000002792863210.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C98F82E9DCB67F951DFAE361EA6C535C70FC9EF9268B7E45A1F92FB59F5D8BA)

* 添加DeepSeek模型（OpenAI协议）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/N8dkCkG3T3aWcwe90VIsjg/zh-cn_image_0000002821743121.png?HW-CC-KV=V1&HW-CC-Date=20261230T011645Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBFD3420E482EC6A3BD1F2E453BFBF78A2791CE33BE265B0EE63C08C5B60FD66)
