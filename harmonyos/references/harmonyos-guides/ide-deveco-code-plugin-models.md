---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-models
title: 配置Models
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 操作指南 > 配置Models
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:51+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:706d8247270bf8937691b19518138592b47ee578fb6fb8d8a93542257f4ec0a5
---

DevEco Code支持通过服务提供商添加和手动添加第三方模型，为自定义Agent提供多样化的模型选择。

## 操作步骤

1. 可通过如下三种方式进入配置页面：
   * 点击菜单栏**File > Settings > AI > Models**（鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting** **> Models**）。
   * 点击DevEco Code界面的Menu中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/0LEMa-8GQWaMxziSEXF3Ew/zh-cn_image_0000002793023270.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=3225F57C6660303870997B2D176514DCACB316E9C847843BAB44392F3F2ED87C)Models卡片。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/j8UbVyMjRU25dzbTKkSCyg/zh-cn_image_0000002821823215.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=464458254BEF32C91450F9F1CA3E329E2DAF6F3A9C10AB947BA1B549B1E07D28)
   * 在输入框的模型下拉框中点击**Add model**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/4XFz8OghQ_yqZRiUZzJSew/zh-cn_image_0000002792863308.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE8E7B6AD0522968A8FE58042253BF01990C6E609B483B5D23BCFBF8429D38D4 "单击放大")
2. 进入配置页面后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/CMBIGkrHQVa267PVdG_uEg/zh-cn_image_0000002821823217.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=396827C3BD9292667DD2242D2AFCB7349BF8CE2A36E4EB460138C0BF2D9F3200 "单击放大")/**Add Model**添加模型，支持通过服务提供商添加和手动添加。
   * 通过服务提供商添加。DevEco Code已预置主流模型服务提供商的配置信息，选择服务提供商，填写对应API Key，选择要对接的模型，点击**Confirm**即可快速接入。
     + **Provider**：必填，服务提供商名称。
     + **API Key**：必填，模型的访问密钥，在服务提供商网站申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/MXhW_JG4QDmKSP8pI3nAeA/zh-cn_image_0000002821823213.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=847AC099D2B0F7823F3B5625B71BF4E97569F1738FCC1B643B39C50CB1C77DA4 "单击放大")
   * 手动添加。填写Provider Name、URL、Protocol、API Key、model-id、model-name后，点击**Confirm**，模型将被添加到列表中。同时，点击**Add Model**可添加多个model-id和model-name。
     + **Provider Name**：必填，服务提供商名称。
     + **URL**：必填，模型的访问地址。
     + **Protocol：**必填，模型的协议，协议类型包括：OpenAI Compatible、OpenAI、Anthropic。
     + **API Key**：选填，模型的访问密钥，在提供商网站申请。
     + **model-id**：必填，模型ID。
     + **model-name**：选填，模型名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/A-_6ncLRSaSPT6EIMBmILA/zh-cn_image_0000002793023266.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4992AEF3955B4EFCAD7C1B3DE3D74ADE8C4E0BB5A02E25379CC4075D07BC6E7)
3. 在模型设置页展示添加成功的所有服务提供商和模型，服务提供商名称为DevEco Code的模型列表是内置模型，当前内置模型为GLM-5.1和GLM-5.3。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/ZPanzaYIR0erJA6zwv2wbA/zh-cn_image_0000002793023268.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=63A5AC409D96175E6A4C14F8470B468BB45243F1C10ECFAB3232A797B0EB4087 "单击放大")
4. 对添加的模型进行编辑或删除。
   * 对于通过服务商添加的模型，将鼠标悬浮或者点击服务提供商时，会显示删除按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/6So-YfWATuSN1R0b1Jra2A/zh-cn_image_0000002792863296.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7127B306BA6A6F5C1C0BCB2506476B8E37658A5AB40048821C27240B847FAD7 "单击放大")

     同时，点击**Add model**进入配置界面后，支持通过**Reset**重置API Key，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/tIEWNNVzTZ2vsR07XIXnow/zh-cn_image_0000002793023264.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=56950487E88D0609F6C13CC7C7AA22D0C339268E3906DA9D64E2B22895CDB013 "单击放大")
   * 对于手动添加的模型，将鼠标悬浮或者点击服务提供商和模型时，会显示编辑、删除操作按钮，支持编辑或删除服务提供商和模型，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/yaPVEL0aRTeNPFyB292WBg/zh-cn_image_0000002792863298.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=466B795D4E435D782123026E95B509D61C5C0C914C97C8EFE03545CAECEF03FC "单击放大")
5. 添加完成后返回DevEco Code，在输入框的模型下拉框中选择已配置的模型，进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/NKiZJDV6RPOTaIGZqAHfvA/zh-cn_image_0000002821823211.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=04FAA1EE70547DF66F197901F60E1761CD8B283B9C6E94A793C41F5764AC9534 "单击放大")
