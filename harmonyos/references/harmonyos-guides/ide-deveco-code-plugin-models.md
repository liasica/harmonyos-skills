---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-models
title: 配置Models
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 操作指南 > 配置Models
category: harmonyos-guides
scraped_at: 2026-12-23T08:16:01+08:00
doc_updated_at: 2026-12-22
content_hash: sha256:bb97e9a4a62e90e019014db5eae361235d4b85c7965c85511d1842874dad3d56
---

DevEco Code支持通过服务提供商添加和手动添加第三方模型，为自定义Agent提供多样化的模型选择。

## 操作步骤

1. 可通过如下三种方式进入配置页面：
   * 点击菜单栏**File > Settings > AI > Models**（鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting** **> Models**）。
   * 点击DevEco Code界面的Menu中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/T1NPyRMgS-mwZIJEAqiktg/zh-cn_image_0000002810431176.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=5052466E0B35AC7E505A9F2AF63B7589D167C0466D0D91ADBCD1C9492FB9095D)Models卡片。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/V1pcUsESSgWywpVBH9DEJA/zh-cn_image_0000002838711095.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=11B8DCC5F0A18C056490696B61D9276E1F26C03F8FD5E3DF54C645836BB20C6D)
   * 在输入框的模型下拉框中点击**Add model**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/swKo2qjbRFuLfOI7zLijYQ/zh-cn_image_0000002838591083.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C6700FD5D89F08DBDA844346FB92A6145142E6471197923C321536CFD5E6907 "单击放大")
2. 进入配置页面后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/3To_UIIqSDWIy9AwrNujrQ/zh-cn_image_0000002838711099.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=CADF6BF068D2B1FDC5D6A8EC988EECD50CAE54C6A22296B360E9CE690665E87F "单击放大")/**Add Model**添加模型，支持通过服务提供商添加和手动添加。
   * 通过服务提供商添加。DevEco Code已预置主流模型服务提供商的配置信息，选择服务提供商，填写对应API Key，选择要对接的模型，点击**Confirm**即可快速接入。
     + **Provider**：必填，服务提供商名称。
     + **API Key**：必填，模型的访问密钥，在服务提供商网站申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/mb0WCewdQ8Kec73sdhQ5NQ/zh-cn_image_0000002810431172.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AB810EFAC477B421857BC082A8BDA7A44371A09C079155DA2E4878AFB5921B2 "单击放大")
   * 手动添加。填写Provider Name、URL、Protocol、API Key、model-id、model-name后，点击**Confirm**，模型将被添加到列表中。同时，点击**Add Model**可添加多个model-id和model-name。
     + **Provider Name**：必填，服务提供商名称。
     + **URL**：必填，模型的访问地址。
     + **Protocol：**必填，模型的协议，协议类型包括：OpenAI Compatible、OpenAI、Anthropic。
     + **API Key**：选填，模型的访问密钥，在提供商网站申请。
     + **model-id**：必填，模型ID。
     + **model-name**：选填，模型名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/UENfdVLXTE-a7P2xlET4UA/zh-cn_image_0000002838591077.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=483FA60CC3EF0C861F120B6A256CBAA724762B7A51579849C9F25B0039DAD5EC)
3. 在模型设置页展示添加成功的所有服务提供商和模型，服务提供商名称为DevEco Code的模型列表是内置模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/bZnzvB-xS1SaikapGw9fEA/zh-cn_image_0000002810591166.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=19B6A86BD5655A530E558CE07DE02835AFEBF2E152C67C2DB059F4B0C603F643 "单击放大")
4. 对添加的模型进行编辑或删除。
   * 对于通过服务商添加的模型，将鼠标悬浮或者点击服务提供商时，会显示删除按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/jg_JaSJaQauOYjlSMkIarA/zh-cn_image_0000002838591079.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=09B693074DC2C40A8149414252E10AAF06A22927DBED08C58F2ED17CF96D387A "单击放大")

     同时，点击**Add model**进入配置界面后，支持通过**Reset**重置API Key，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/wPA1TMvRQ06jibpFcqtSfw/zh-cn_image_0000002810591168.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB2AFEAD1968F3E51D6FBD1DA7236BCAD0172A21515A26FCC349FBB918C451A8 "单击放大")
   * 对于手动添加的模型，将鼠标悬浮或者点击服务提供商和模型时，会显示编辑、删除操作按钮，支持编辑或删除服务提供商和模型，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/TYyl8f7iRNWn1whEkjCgtA/zh-cn_image_0000002810431168.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C63EDB02DA03C0564CB6C05AA807205B180774EBB353492E3DC20FD2FB2F2E1 "单击放大")
5. 添加完成后返回DevEco Code，在输入框的模型下拉框中选择已配置的模型，进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/MS9SQiJbTV28BFm5c9OxRQ/zh-cn_image_0000002838711093.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=3827FC5AE6DAE49217CE528D3E435BCB49BBF92EAFB9DBBD4B6240F0CD00C49F "单击放大")
