---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-models
title: 配置Models
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 操作指南 > 配置Models
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:41+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:93c3f8355dbf31a7a336e140e51ea5847dbf4a323c2626389d0399fb1a8a4a90
---

DevEco Code支持通过服务提供商添加和手动添加第三方模型，为自定义Agent提供多样化的模型选择。

## 操作步骤

1. 可通过如下三种方式进入配置页面：
   * 点击菜单栏**File > Settings > AI > Models**（鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting** **> Models**）。
   * 点击DevEco Code界面的Menu中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/VLsB2ZBtRJKs2dzoPTTqnA/zh-cn_image_0000002793023270.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=B67606C90A0A3E90EE65BDD3ACEF93440E34F4D46DD1AF3A524D35377D43859A)Models卡片。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/7HU2LVp4ShS8FxDPFRVLcQ/zh-cn_image_0000002821823215.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=621AA40846CE6D49D828ECB44D47F0646F3A1BAE76F05A531B8015BB80192965)
   * 在输入框的模型下拉框中点击**Add model**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/vPlxC4GoQlWbic-62i6XgQ/zh-cn_image_0000002792863308.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=A273BBB55235DC29DB71DFA47BBBC987D2F69958D202D3BB16AA11FF4B04005D "单击放大")
2. 进入配置页面后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/XM-em-ZIS2WmZmhi-ZKZsw/zh-cn_image_0000002821823217.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=70046D0B388EB7FAB0AB4964F5773B2EB855622193B626F99D95585D674E1F05 "单击放大")/**Add Model**添加模型，支持通过服务提供商添加和手动添加。
   * 通过服务提供商添加。DevEco Code已预置主流模型服务提供商的配置信息，选择服务提供商，填写对应API Key，选择要对接的模型，点击**Confirm**即可快速接入。
     + **Provider**：必填，服务提供商名称。
     + **API Key**：必填，模型的访问密钥，在服务提供商网站申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/aPpTXIHVTHScvrFut3DvgQ/zh-cn_image_0000002821823213.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA3D69AF0D741EE768D97D0ADA4AB7A8CB9A0CF880FAB57A963A50ECDFC595CE "单击放大")
   * 手动添加。填写Provider Name、URL、Protocol、API Key、model-id、model-name后，点击**Confirm**，模型将被添加到列表中。同时，点击**Add Model**可添加多个model-id和model-name。
     + **Provider Name**：必填，服务提供商名称。
     + **URL**：必填，模型的访问地址。
     + **Protocol：**必填，模型的协议，协议类型包括：OpenAI Compatible、OpenAI、Anthropic。
     + **API Key**：选填，模型的访问密钥，在提供商网站申请。
     + **model-id**：必填，模型ID。
     + **model-name**：选填，模型名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/DgU2O-37TdyfeNPsGZ2Etg/zh-cn_image_0000002793023266.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAA065CF94E2DBB7CFEF24C82D5C43CB6A7FCE14E179DE9B2FACFD811002E949)
3. 在模型设置页展示添加成功的所有服务提供商和模型，服务提供商名称为DevEco Code的模型列表是内置模型，当前内置模型为GLM-5.1和GLM-5.3。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/gPhiwCHfQby8jmCHtn7kpA/zh-cn_image_0000002793023268.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6787CCCD4D1B5D084AB25B4591709A220238B6E7BB839EB1C3A5755740CAAA0 "单击放大")
4. 对添加的模型进行编辑或删除。
   * 对于通过服务商添加的模型，将鼠标悬浮或者点击服务提供商时，会显示删除按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/JU9wX0plSDuEWlnTGd9Oxg/zh-cn_image_0000002792863296.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=167BA7CE45DF751ABD578A0420E649CEE56B845375E0AA871BA0C3280C232AB9 "单击放大")

     同时，点击**Add model**进入配置界面后，支持通过**Reset**重置API Key，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/wNcAwwBsREuEftQ_SWPgDw/zh-cn_image_0000002793023264.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=A38F0680FD990C8BF999D307BDB8197BA59272EF0877A99FB8E09A81AA0A62F9 "单击放大")
   * 对于手动添加的模型，将鼠标悬浮或者点击服务提供商和模型时，会显示编辑、删除操作按钮，支持编辑或删除服务提供商和模型，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/QzBwJg-hRpOeLdYabAtD1Q/zh-cn_image_0000002792863298.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FF3FB708DE8CE144A2D781F03A2C7F6875261CC5E1E9C65554467C60EC30DAB "单击放大")
5. 添加完成后返回DevEco Code，在输入框的模型下拉框中选择已配置的模型，进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/DkCpVtVZQW-ZAHhipIy4Rg/zh-cn_image_0000002821823211.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=52EDB3E3461154436710BA813C543B8A49568F8294A71A522B3BBF2045F9E957 "单击放大")
