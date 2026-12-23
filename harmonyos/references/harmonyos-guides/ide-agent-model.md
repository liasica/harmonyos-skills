---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-model
title: 模型（Model）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 模型（Model）配置
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:51+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:0a152573dce410e7f451cc0af250ba04f57630aaa71870a3a50810bd5a3729dd
---

CodeGenie支持通过Gemini-API和OpenAI-API协议接入第三方模型，为自定义Agent提供多样化的模型选择。

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持通过OpenAI-API协议接入第三方模型。

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持通过Gemini-API协议接入第三方模型，以及新增Built-in Models内置模型。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始， 支持通过服务提供商接入三方模型，URL接入时支持使用Ollama协议的三方模型。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/fAWCTBNcT1qMGJ7QE5wX0g/zh-cn_image_0000002810591150.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=C17474AB20C14661FF635BD14133967E1F00638F1F9021862101338074CBD695 "单击放大")按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/Zv-iEaAvQaWNl-sZ5bVqoQ/zh-cn_image_0000002838711079.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2BD9501DDE147B46D5893103832166CF262EA0B04CE28018DE39A8995D68C99)按钮，选择**Model**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/kElzzhqeS26UMBIdFwIGVQ/zh-cn_image_0000002838711087.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2D2F8E03F81F3CDF3F13B0C0E2E6064C2B499765AEBD4D862ADF28A4EB28C2E "单击放大")
2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/D1-hJwd6RlmBSgUZ1OfQ2g/zh-cn_image_0000002810591154.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=8632C7F82FB9FD93393C629C969E03D35DC1D0A3CD4C0A14D9B471C62C87ECCB "单击放大")按钮添加模型，当前支持通过Service Provider（服务提供商）和URL两种方式添加，推荐使用Service Provider方式。
   * 通过服务提供商添加。CodeGenie已预置主流模型服务商的配置信息，填写API Key即可快速接入。

     填写**Name**、**Provider**、**API Key**、**Model**字段后，点击**Add**，校验成功后模型将被添加到列表中。
     + **Name**：模型名称。
     + **Provider**：模型的提供商，可选项包括OpenAI、Gemini、DeepSeek、Alibaba Cloud、Z.ai。
     + **API Key**：模型的访问密钥，在提供商网站申请。
     + **Model**：模型的标识。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/8z4Li0EoQA6SEz3nYZ6eGw/zh-cn_image_0000002810591158.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAB00C84B60AB68C141379B8E0DA132CDE371CD37E0495FCC0CCD2BE363622CA "单击放大")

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/7e3-hi3NRga2c98BXZ9icg/zh-cn_image_0000002810431164.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=553B9EAC38E989B9781DE4DB365C3CCB2350152B5C38083647E25C773970B4A3 "单击放大")

     **说明** 

     配置说明、URL配置示例等内容请参考[通过URL添加模型](ide-agent-model.md#section1684210554158)。
3. 在**All Models**下展示所有添加成功的模型，Built-in Models为内置模型，Custom Models为三方模型（自定义模型）。将鼠标悬浮在三方模型上会显示两个操作按钮：编辑、删除，方便开发者管理三方模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/n7jMNy3OTxKOV9i0eiuykA/zh-cn_image_0000002810591156.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=741EE998241AE933D1378CFA508BEF68DF34F1EB2CF40920FD8312FC9D3C42F4)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/MY3X0JcfQYKYHV6wS0icWg/zh-cn_image_0000002838711085.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A1209FABB8FA4F23BF3BE9CE37C8F4BBA27BCC6A70CEA2505BE9D2CAA0549F9)

* 添加DeepSeek模型（OpenAI协议）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/j7npok-YSPa3CUUDbf-pNw/zh-cn_image_0000002838711081.png?HW-CC-KV=V1&HW-CC-Date=20261223T001551Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0D2EBB2254CF6F53AF6D1C55DA3110C7AC92C78191CBCC4F2463ED002CEB779)
