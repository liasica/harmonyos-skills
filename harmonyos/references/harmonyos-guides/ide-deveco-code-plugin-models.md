---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-models
title: 配置Models
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 操作指南 > 配置Models
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:56+08:00
doc_updated_at: 2026-12-22
content_hash: sha256:cb1b3e24b4e219ba0cc0569e92c232920c01eccd3347f2dfda1246929820c86c
---

DevEco Code支持通过服务提供商添加和手动添加第三方模型，为自定义Agent提供多样化的模型选择。

## 操作步骤

1. 可通过如下三种方式进入配置页面：
   * 点击菜单栏**File > Settings > AI > Models**（鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting** **> Models**）。
   * 点击DevEco Code界面的Menu中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/zJ3x5ZeOQRufUawKTRtvVQ/zh-cn_image_0000002793023270.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=432BEF121BC50A9720F355834EF24CCB9A4694BF5040848227911F3CEECF2CA0)Models卡片。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/A_dV4O-7S-6zYSoVQ04TGw/zh-cn_image_0000002821823215.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7B7E59FE1E5C9583941DB7FBC825B446F3E43CAD6D4EE406BF23308E8D634A2)
   * 在输入框的模型下拉框中点击**Add model**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/DAt012qLTu-zJ1Ux-YDfrQ/zh-cn_image_0000002839475861.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D7B7C86AFD05BFF06EB117F064EF32FBBEA64F5C2273DBDE761E0F7B548EBEF)
2. 进入配置页面后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/eteUXnHcQqGoeeZ8Ri6RHA/zh-cn_image_0000002821823217.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=C48E419685FEC85BD2BF531A78453D5002A7CE5C14448DA46E47957BECE3B259 "单击放大")/**Add Model**添加模型，支持通过服务提供商添加和手动添加。
   * 通过服务提供商添加。DevEco Code已预置主流模型服务提供商的配置信息，选择服务提供商，填写对应API Key，选择要对接的模型，点击**Confirm**即可快速接入。
     + **Provider**：必填，服务提供商名称。
     + **API Key**：必填，模型的访问密钥，在服务提供商网站申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/gnfU3cpjSX-tmABYaFYluQ/zh-cn_image_0000002821823213.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DD5DD98C08D99DD98E6A6140E1AE2712D3DF9E38154DE5276686D5A70824F0F "单击放大")
   * 手动添加。填写Provider Name、URL、Protocol、API Key、model-id、model-name后，点击**Confirm**，模型将被添加到列表中。同时，点击**Add Model**可添加多个model-id和model-name。
     + **Provider Name**：必填，服务提供商名称。
     + **URL**：必填，模型的访问地址。
     + **Protocol：**必填，模型的协议，协议类型包括：OpenAI Compatible、OpenAI、Anthropic。
     + **API Key**：选填，模型的访问密钥，在提供商网站申请。
     + **model-id**：必填，模型ID。
     + **model-name**：选填，模型名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/55OBIkBfSOSYEsyu1hvlnA/zh-cn_image_0000002793023266.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=11640C42072A85050B95F1442C277B9E3069E2EA91B8D2E6F90835ED3A952387)
3. 在模型设置页展示添加成功的所有服务提供商和模型，服务提供商名称为DevEco Code的模型列表是内置模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/_9onVNG9TeuDbn7d4y05Mw/zh-cn_image_0000002793023268.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=85304676077F9EA7CEE2FC014137D59E5C2B86FB7336BED1F43B56DE1C3A845C "单击放大")
4. 对添加的模型进行编辑或删除。
   * 对于通过服务商添加的模型，将鼠标悬浮或者点击服务提供商时，会显示删除按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/onK47E2zReaRrBqsK3JsUg/zh-cn_image_0000002792863296.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE068799207BB59F2B3DD713FB365CE5D81BC958DE0A20D6FD7EA3E1673B8127 "单击放大")

     同时，点击**Add model**进入配置界面后，支持通过**Reset**重置API Key，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/CAHXKX3-STmKsmT6AX-DWw/zh-cn_image_0000002793023264.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F7857ECB02A202790EB29C1914B26BDDDBDDC42FD77864CF5D3970B2C4A0943 "单击放大")
   * 对于手动添加的模型，将鼠标悬浮或者点击服务提供商和模型时，会显示编辑、删除操作按钮，支持编辑或删除服务提供商和模型，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/NrzLOx8ARHqcbf74E9y2CQ/zh-cn_image_0000002792863298.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D9677A4E9434AE09794C648DAFBEF7E80173F63900CD11BEBDB7DD4A6859197 "单击放大")
5. 添加完成后返回DevEco Code，在输入框的模型下拉框中选择已配置的模型，进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/BUmqnQ5uQ6qXM9TlGib5jw/zh-cn_image_0000002839381813.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=6926E7843DB7594E02096B1EF382577D83724A7EDBD18BD556BECA0C195D1902 "单击放大")
