---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-models
title: 配置Models
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 操作指南 > 配置Models
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:09+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:2664e4e8c151a515330b97c1626cdd8e8eb241f9f2aebdfa8f4322f8f56ff1d2
---

DevEco Code支持通过服务提供商添加和手动添加第三方模型，为自定义Agent提供多样化的模型选择。

## 操作步骤

1. 可通过如下三种方式进入配置页面：
   * 点击菜单栏**File > Settings > AI > Models**（鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting** **> Models**）。
   * 点击DevEco Code界面的Menu中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/NGMRZ9MGSPKMaWbel8tZUQ/zh-cn_image_0000002793023270.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=F17130BFC55C4F95AB3E04AFBA889F2E615C36D645871226D6B17F9DE69B122E)Models卡片。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/n5Cs6zdKRb6HS398mbMc4g/zh-cn_image_0000002821823215.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9C4A0F2E99B915EE45D7ABB080341B4D216D816633446E040A418C07331D59F)
   * 在输入框的模型下拉框中点击**Add model**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/A3wQqjYNT3q0biATzCo_Tw/zh-cn_image_0000002792863308.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FA9091192FD2EE28148B195B5E04E97E43C692C44C9BEA37F57FF2C51841B3E "单击放大")
2. 进入配置页面后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/wl0lOgQ3R82Myqn-1bNJ_Q/zh-cn_image_0000002821823217.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=D29A187505697D11C7E54EC98FD620A8847EB18D9D0FE666D62DC21DA6B72BA3 "单击放大")/**Add Model**添加模型，支持通过服务提供商添加和手动添加。
   * 通过服务提供商添加。DevEco Code已预置主流模型服务提供商的配置信息，选择服务提供商，填写对应API Key，选择要对接的模型，点击**Confirm**即可快速接入。
     + **Provider**：必填，服务提供商名称。
     + **API Key**：必填，模型的访问密钥，在服务提供商网站申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/WdxmeZesQuWZadSUpPvlhA/zh-cn_image_0000002821823213.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=111E22B583C4FBB62D02E9782E52B657CAEAE1D6B6B394105DE560FC476F8D48 "单击放大")
   * 手动添加。填写Provider Name、URL、Protocol、API Key、model-id、model-name后，点击**Confirm**，模型将被添加到列表中。同时，点击**Add Model**可添加多个model-id和model-name。
     + **Provider Name**：必填，服务提供商名称。
     + **URL**：必填，模型的访问地址。
     + **Protocol：**必填，模型的协议，协议类型包括：OpenAI Compatible、OpenAI、Anthropic。
     + **API Key**：选填，模型的访问密钥，在提供商网站申请。
     + **model-id**：必填，模型ID。
     + **model-name**：选填，模型名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/qeZppLchT0SolDo9vRzx_g/zh-cn_image_0000002793023266.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CCADDD80164BD9909A4DEB5BA5F00D39D6FDCD7424EDD64644A7508D79F9959)
3. 在模型设置页展示添加成功的所有服务提供商和模型，服务提供商名称为DevEco Code的模型列表是内置模型，当前内置模型为GLM-5.1和GLM-5.3。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/0MTfsvrcRuuPY92l3HDfwQ/zh-cn_image_0000002793023268.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=4919396F161467EAA8CC559F8AB4FBEA2F63CC94E96577F5FFEB490901E11E63 "单击放大")
4. 对添加的模型进行编辑或删除。
   * 对于通过服务商添加的模型，将鼠标悬浮或者点击服务提供商时，会显示删除按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/-X_hItV0RFmTMUf972I8kg/zh-cn_image_0000002792863296.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DA8B8BC9F2C0BE640B876A6459E475CC1BB65A683E0A148B108594D5B6D7CE0 "单击放大")

     同时，点击**Add model**进入配置界面后，支持通过**Reset**重置API Key，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/an9zhicJT6OocQoPZFKU0A/zh-cn_image_0000002793023264.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=9361AF0F5606A7EF7A9AC66CCFC8FA16011CDAC576DB0B8D2D5123D929C8ED6F "单击放大")
   * 对于手动添加的模型，将鼠标悬浮或者点击服务提供商和模型时，会显示编辑、删除操作按钮，支持编辑或删除服务提供商和模型，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/MFzdUvgjQwaZuuhQxcc-Qg/zh-cn_image_0000002792863298.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=F25A3488B842A21972B88466EB10D2E6638A253EF609F180BB5CC0FCD05F60B4 "单击放大")
5. 添加完成后返回DevEco Code，在输入框的模型下拉框中选择已配置的模型，进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/-KnLz_EhRUeQ4s7o4CNEaA/zh-cn_image_0000002821823211.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=9562CA44FCD958D5D4D284594F830728C33B68F7E61DA80A4CA13D38FE930EB7 "单击放大")
