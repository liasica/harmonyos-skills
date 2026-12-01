---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-model
title: 模型（Model）配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 自定义智能体配置 > 模型（Model）配置
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:28+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:50a1637e3c7d67659281102b059dcc314d7e450cf03043bb98f3dca6bb6b8aff
---

CodeGenie支持通过Gemini-API和OpenAI-API协议接入第三方模型，为自定义Agent提供多样化的模型选择。

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持通过OpenAI-API协议接入第三方模型。

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持通过Gemini-API协议接入第三方模型，以及新增Built-in Models内置模型。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始， 支持通过服务提供商接入三方模型，URL接入时支持使用Ollama协议的三方模型。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/UAvgRF5KQdyvpulQjs3jeg/zh-cn_image_0000002792863202.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=F47A22120B5C5A7E639959DCCB5D5B833939723B5F2D3834499E5B394CE27A27 "点击放大")按钮，或者点击界面右上方**Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/Q0GQC1VOT6mtiEbTQqX_bQ/zh-cn_image_0000002792863214.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DD0D2A9609CE74B9D4E1F166351EF58633B10AB60543C465315BCD6C56E8D63)按钮，选择**Model**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/HKeoA7-uS2u0LR9ejF_9gA/zh-cn_image_0000002792863208.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE01FF9C22110DDE1799A990F638CFF71C3BFCDB8A6B103134C139AB0EAEDBB0 "点击放大")
2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/iFCwgHv9Ski61oCuLHE_-A/zh-cn_image_0000002821743123.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FA94EA8A0DE74B8477247881D63D1149FC53CEA066AE4785C251D8D1027FB41 "点击放大")按钮添加模型，当前支持通过Service Provider（服务提供商）和URL两种方式添加，推荐使用Service Provider方式。
   * 通过服务提供商添加。CodeGenie已预置主流模型服务商的配置信息，填写API Key即可快速接入。

     填写**Name**、**Provider**、**API Key**、**Model**字段后，点击**Add**，校验成功后模型将被添加到列表中。
     + **Name**：模型名称。
     + **Provider**：模型的提供商，可选项包括OpenAI、Gemini、DeepSeek、Alibaba Cloud、Z.ai。
     + **API Key**：模型的访问密钥，在提供商网站申请。
     + **Model**：模型的标识。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/pDhte6_uSRyleDqOvquZfg/zh-cn_image_0000002821743115.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EE887ED6877813C10599C97C075A26816C5D67A1762E778E95185E73E5156D8 "点击放大")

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/wnD5iL0cTmulP9ddKkZ8Gg/zh-cn_image_0000002792863206.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BD2B1274AA76063ADC5C911D39878D50A47AD30403E4C23416109993CF922DF "点击放大")

     **说明** 

     配置说明、URL配置示例等内容请参考[通过URL添加模型](ide-agent-model.md#section1684210554158)。
3. 在**All Models**下展示所有添加成功的模型，Built-in Models为内置模型，Custom Models为三方模型（自定义模型）。将鼠标悬浮在三方模型上会显示两个操作按钮：编辑、删除，方便开发者管理三方模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/RY5C9sjnRueHmogQl9SKpw/zh-cn_image_0000002821743117.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADDE187F2EFB51F9102882FEAFF8B5808BE38E44562D701F100AA236E910962B)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/FVYqL0GxS-OAuBIrI2GBRw/zh-cn_image_0000002792863210.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=3981BBE4DF769F2BA057C9453F2F3BFF54225955F83EB5BED1D269DB09BB7859)

* 添加DeepSeek模型（OpenAI协议）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/9ZRhzb1jSrqfg1TrU-0M4g/zh-cn_image_0000002821743121.png?HW-CC-KV=V1&HW-CC-Date=20261201T092128Z&HW-CC-Expire=31536000000&HW-CC-Sign=260F3840CE3DF609155786E07ED4F03DADF4BF9F50B4635CCF45C9BF1DE8B86A)
