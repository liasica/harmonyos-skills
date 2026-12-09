---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-model
title: 模型（Model）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 模型（Model）配置
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:28+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:19914547cf0a1803f86ba6b692e5cc2f3c99e866ea594dfe056c3e2cd5a23c1d
---

CodeGenie支持通过Gemini-API和OpenAI-API协议接入第三方模型，为自定义Agent提供多样化的模型选择。

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持通过OpenAI-API协议接入第三方模型。

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持通过Gemini-API协议接入第三方模型，以及新增Built-in Models内置模型。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始， 支持通过服务提供商接入三方模型，URL接入时支持使用Ollama协议的三方模型。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/kza_vKfGSreTAfOeaWy2Yw/zh-cn_image_0000002792863202.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA90A4341BAB882289C4B5E16198CC168D894BCCDF5F5D43A7DB205C7B11C8F3 "单击放大")按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/-LLIzzMVTcWhOQO9WDCyAg/zh-cn_image_0000002792863214.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF191AF486F53764DB22470F9039AD2FC986D46D5CB5021BD3501D856DBFE75A)按钮，选择**Model**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/rRHtEEkVSUmTmJR2yLz-QQ/zh-cn_image_0000002792863208.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBC954AF8625451D1888C4ECF7C5701FBDC2F1C8F762B4F1DD77B362560244C8 "单击放大")
2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/JgwKhOFnSmeOaPLPsxitWA/zh-cn_image_0000002821743123.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=E77B6442D2258B354621AD67593D7785BC97BF68D6B31C5160798785FBEA1914 "单击放大")按钮添加模型，当前支持通过Service Provider（服务提供商）和URL两种方式添加，推荐使用Service Provider方式。
   * 通过服务提供商添加。CodeGenie已预置主流模型服务商的配置信息，填写API Key即可快速接入。

     填写**Name**、**Provider**、**API Key**、**Model**字段后，点击**Add**，校验成功后模型将被添加到列表中。
     + **Name**：模型名称。
     + **Provider**：模型的提供商，可选项包括OpenAI、Gemini、DeepSeek、Alibaba Cloud、Z.ai。
     + **API Key**：模型的访问密钥，在提供商网站申请。
     + **Model**：模型的标识。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/OmkzyoHXQnyYMoitLFuYHg/zh-cn_image_0000002821743115.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=F759BB8A5B5E2F9B9F53CA7952C1E5ED4D7D485E59C8F8CA0CFA4D8B79300559 "单击放大")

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/WSjdCzX4Tp-DQF1AXLi6Iw/zh-cn_image_0000002792863206.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=15DEB59C106E6F231229C9ED9F0D395733E1B3458FB429AC61E0CB794A6585CA "单击放大")

     **说明** 

     配置说明、URL配置示例等内容请参考[通过URL添加模型](ide-agent-model.md#section1684210554158)。
3. 在**All Models**下展示所有添加成功的模型，Built-in Models为内置模型，Custom Models为三方模型（自定义模型）。将鼠标悬浮在三方模型上会显示两个操作按钮：编辑、删除，方便开发者管理三方模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/WXP56V3eQ_6Dw0yvUTo5iA/zh-cn_image_0000002821743117.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3E690F986B5D59F8FEBEB08DB290FE82244A8684686D90CF3D88F40D99762C1)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/vQhXaNAbReqbV7OSDm98oQ/zh-cn_image_0000002792863210.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8ECEFC8681AC22A175D7958C4431E9D3FC0BDB626B87C51F628846CDC548946)

* 添加DeepSeek模型（OpenAI协议）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/Zx_njRJIQM227-FeNnJxKg/zh-cn_image_0000002821743121.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=864C49D3ED2FE99366E2ECD643F69B9EC90DF18F50E09D62E109D33183CC43F1)
