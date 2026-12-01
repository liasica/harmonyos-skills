---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-models
title: 配置Models
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 操作指南 > 配置Models
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:42+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:d156ad603b74b8a7248222847312fa595a2bb4f73b343a6c10fcdbfe76f57599
---

DevEco Code支持通过服务提供商添加和手动添加第三方模型，为自定义Agent提供多样化的模型选择。

## 操作步骤

1. 可通过如下三种方式进入配置页面：
   * 点击菜单栏**File > Settings > AI > Models**（鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting** **> Models**）。
   * 点击DevEco Code界面的Menu中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/PESF2J8oTH234YNPg8Vu-A/zh-cn_image_0000002793023270.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=15DD80C37F24E7252FCEF7E4540D553E4D2BF9B0CA65F756F983E2A12EEEFB99)Models卡片。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/rlgGfJ8CS5qfKNGc8LazKw/zh-cn_image_0000002821823215.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=12C0F3E2EAE69AF0CED10B0765BAB076F990B46DB13C4D3214775FF4BB2D5279)
   * 在输入框的模型下拉框中点击**Add model**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/CiSduh3HSeSA5oAZ4flplQ/zh-cn_image_0000002792863308.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C91ABAA2EB13760776538C345F3D6391293E1178AAC31CB236951ED11DFF68A "点击放大")
2. 进入配置页面后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/7-T9OveQRGqhR1aOd_NVFw/zh-cn_image_0000002821823217.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=585BB07E8900117C2C7E196586A3F5807EE3B8BD2C9AB969597F0AC1A003B231 "点击放大")/**Add Model**添加模型，支持通过服务提供商添加和手动添加。
   * 通过服务提供商添加。DevEco Code已预置主流模型服务提供商的配置信息，选择服务提供商，填写对应API Key，选择要对接的模型，点击**Confirm**即可快速接入。
     + **Provider**：必填，服务提供商名称。
     + **API Key**：必填，模型的访问密钥，在服务提供商网站申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/8pkDMkFkQ0-0ZlxByTY5iw/zh-cn_image_0000002821823213.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=D898B5C142C4E75BE5FEC02844802AB3143A91CF07071D5413FBFEBB877449BF "点击放大")
   * 手动添加。填写Provider Name、URL、Protocol、API Key、model-id、model-name后，点击**Confirm**，模型将被添加到列表中。同时，点击**Add Model**可添加多个model-id和model-name。
     + **Provider Name**：必填，服务提供商名称。
     + **URL**：必填，模型的访问地址。
     + **Protocol：**必填，模型的协议，协议类型包括：OpenAI Compatible、OpenAI、Anthropic。
     + **API Key**：选填，模型的访问密钥，在提供商网站申请。
     + **model-id**：必填，模型ID。
     + **model-name**：选填，模型名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/NRRcw9W5S7qeJ2Ib-TDspQ/zh-cn_image_0000002793023266.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=26B748FB3190E8943075DF8288C99220687CD79072391B23DB4191A0674D3722)
3. 在模型设置页展示添加成功的所有服务提供商和模型，服务提供商名称为DevEco Code的模型列表是内置模型，当前内置模型为GLM-5.1和GLM-5.3。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/e6JQxbv6Sc-QUi7lgQPhag/zh-cn_image_0000002793023268.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=13948D7DF9BA2D5FA926884C4EF78801501A60528DE76BE634539234EADABA81 "点击放大")
4. 对添加的模型进行编辑或删除。
   * 对于通过服务商添加的模型，将鼠标悬浮或者点击服务提供商时，会显示删除按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/CS9ndNXwTtOLrq2ie3oiJg/zh-cn_image_0000002792863296.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=C787F518315004E3C364FE120FC8982430CD764E9442035292F411BC2E407E72 "点击放大")

     同时，点击**Add model**进入配置界面后，支持通过**Reset**重置API Key，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/ESrY0VwwT1edWiYGLbXA8w/zh-cn_image_0000002793023264.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=00C9180F40B96682ED60881356119B175AD2619953B8E37D87A8F34BEF58C085 "点击放大")
   * 对于手动添加的模型，将鼠标悬浮或者点击服务提供商和模型时，会显示编辑、删除操作按钮，支持编辑或删除服务提供商和模型，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/xKPpj-TIS5Ot1NsAWyJrVw/zh-cn_image_0000002792863298.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=202785D8452EA25C93380AB5C6AD98C3B847BA42F53310A37E360D8E756ADE72 "点击放大")
5. 添加完成后返回DevEco Code，在输入框的模型下拉框中选择已配置的模型，进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/Y0kGOE-aRZqZtJiQjWhCeQ/zh-cn_image_0000002821823211.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A1E63245E26D225E12F7FCA07C13FDF1BC8EBDC9A0F43894911DA6A71F23A6B "点击放大")
