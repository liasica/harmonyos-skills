---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-intent2
title: 意图装饰器生成和小艺智能体创建
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 意图装饰器生成和小艺智能体创建
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:40+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:5517a43efecd7e22f1e8b3a97d5853ae613a48c64c9efcade6a754fe001ef448
---

通过装饰类或方法可以将应用的功能定义为"意图"，然后将应用功能以"意图"形式集成至系统入口。用户通过系统入口（如语音助手、智能推荐卡片）触发意图执行，即可便捷使用应用提供的功能。

从DevEco Studio 6.0.0 Beta2开始，CodeGenie新增通过装饰器开发意图的功能，支持生成五类意图装饰器。同时，DevEco Studio新增Application Agent入口，通过该入口可完成意图插件注册、智能体创建等，提升开发效率。

## 使用约束

* 使用API 20及以上版本。
* 仅支持使用团队账号登录时，添加意图插件。
* 应用在AGC已注册，具体可参考[创建HarmonyOS应用](../app/agc-help-create-app-0000002247955506.md#section1772711713288)。
* 生成意图装饰器时使用HarmonyOS Ask智能体。

## 意图装饰器分类

CodeGenie提供了几类意图装饰器，开发者可根据业务场景进行选择，具体请参考[意图装饰器定义](../harmonyos-references/js-apis-app-ability-insightintentdecorator.md)：

* @InsightIntentLink装饰器：在class头部或内部位置唤起意图装饰器，在class上方插入生成的代码。
* @InsightIntentPage装饰器：在@Component头部/struct结构体内部/选中整个结构体区域唤起意图装饰器，在@Entry上方插入生成的代码。
* @InsightIntentFunction装饰器：在类中静态方法区域唤起意图装饰器，在class上方插入@InsightIntentFunction，在class内部插入@InsightIntentFunctionMethod生成内容。
* @InsightIntentForm装饰器：在继承FormExtensionAbility的class头部或内部唤起意图装饰器，在class上方插入生成的代码。
* @InsightIntentEntry装饰器：在直接继承InsightIntentEntryExecutor的class头部或内部唤起意图装饰器，在class上方插入生成的代码。

### @InsightIntentLink装饰器

1. 打开module.json5文件，配置**abilities > skills > uris**字段。uri格式要求请参考[应用链接说明](app-uri-config.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/ZcFZJ6P-Q0eooxYfareURQ/zh-cn_image_0000002821823203.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8EF8294F2407C5F80B34B6372E1985F167F25307DCD284DF237F14EDFA242DA "单击放大")
2. 在class头部或内部位置，右键选择 **CodeGenie > Insight Intent > Link Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/yXHNn7VtSU-vjTTV03HlTw/zh-cn_image_0000002792863288.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CF8E33A5101151F19AF3D0235847658370AB258DE0FC863AE4077B9F94542A9 "单击放大")
3. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/ug3mvQxoQMicjwO0vFmq6g/zh-cn_image_0000002821823195.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=305C634FE2B06BD6CC4F3ED9167FFC0C0F94BC18842375BBC359ADEB5DE418E1 "单击放大")
4. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在class上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/5otUU3OVQHydnrUdO1o2fw/zh-cn_image_0000002821823201.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=48B610A8FC0D29E8DB20C81E1E24AD2729D4380F0C78AE5752179D305A077DDE "单击放大")

### @InsightIntentPage装饰器

基于组件导航（Navigation）的子页面使用，@Component和struct需成对出现。

1. 在@Component头部\struct结构体内部\选中整个结构体区域，点击**右键 > CodeGenie > Insight Intent > Page Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/dybnOp3rSy-IIhIrpR1JGg/zh-cn_image_0000002821743211.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=D162A1C1009D1DFB08005D33C99A1B05832F58C7EBF6B202629FE97ED9C94080 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/aJM4w-GWQy6tXAsCb4lwRA/zh-cn_image_0000002793023260.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=C629CC8FFAE4CB6D78F148DD8CF7E1A8C916C2B0C44B5884ACFBFCA7164C22CB "单击放大")
3. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在@Entry上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/OXDn2kH9Q1uLwytgtl9V2A/zh-cn_image_0000002792863302.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1D9E49A4171CEDC2711A341ED1DA17DEC112DD928C8A87D402672E6B2F92AF6 "单击放大")

### @InsightIntentFunction装饰器

1. 在类中静态方法区域，右键选择 **CodeGenie > Insight Intent > Function Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/xvwwuWyARMOTuQbryUhNhg/zh-cn_image_0000002792863300.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFBC6E6E4BAE1085B8CCE85F0E0528849A551DA9EF7327CDA61828F782E2B741 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/wQWTyOTJTCKUF6IOJQsLmA/zh-cn_image_0000002793023246.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=3540825CA4B0D0E93C4118820F36092A4A043244932AB9F38D4834636002C17C "单击放大")
3. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在class上方插入@InsightIntentFunction，在class内部插入@InsightIntentFunctionMethod生成内容。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/ToM4zfPBS1urCrkf8PcX9g/zh-cn_image_0000002821743195.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=5037E99ED2361DBAF101CD9669B93F69D489AF1DFCE88991E53F86C9BFB9DEA5 "单击放大")

### @InsightIntentForm装饰器

1. 基于FormExtensionAbility使用，在继承FormExtensionAbility的class头部或内部，右键选择**CodeGenie > Insight Intent > Form Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/npiTZVpaTBuSiVboIbSE1Q/zh-cn_image_0000002792863290.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD76C8DBE02873093C01D3D3652685968F56EA11686BBEA594538E7717006F5F "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/t_AgxfBaQD6wrAaF3zvgAA/zh-cn_image_0000002821743205.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=52AB2D936332A318ADE7F229A73C8115F998FD1B2B6E7CD8433070F08945518A "单击放大")
3. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/495Gsgj_S2mgLc70r9y6nw/zh-cn_image_0000002821743213.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=D72A36E3437CDDD4546B04F9F420D81CF7054501BEA69CA460342FDB7DCE6EBF "单击放大")

### @InsightIntentEntry装饰器

1. 基于InsightIntentEntryExecutor使用，在直接继承InsightIntentEntryExecutor的class头部或内部，右键选择**CodeGenie > Insight Intent > Entry Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/apVnwDSRSyi10JDqEduwkg/zh-cn_image_0000002821743197.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=A29A31CFAA76CA5C734E758E565D92595A2497AA60433017226B2A287E18F6A2 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/Fqh_K3NhTxuINSMVWFl-Rw/zh-cn_image_0000002793023254.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=28C146D56E07BB896C21C392897FA9EF364F34B10B4030188D23C0837E694FB7 "单击放大")
3. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/Vz8bTuRdSuioWerQm5WvkA/zh-cn_image_0000002792863306.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2A9E2F945F0A0D2F99904601D92BE59445FACBF6F42DE9DEA76B85BCA5525DA "单击放大")

## 生成意图插件和创建小艺智能体

1. 点击DevEco Studio右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/T5taeOJOQkGQ4hEupiTwfg/zh-cn_image_0000002793023258.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=23C565DC470E8E9BE500330A9E8697489414B64C1C53432115A970C563D67099)图标登录个人账号，再切换至个人所在的团队账号。

   **说明** 

   * 个人账号需要完成实名认证。
   * 如下企业开发者账号为某团队账号名称，仅供参考。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/91eOIIvLTmm3zwo5YaIFhg/zh-cn_image_0000002821743215.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9BBAFB460DCC6A43C82E564D121614D8596C72EFFBEC1EEAE81810EE4168FAA)
2. 在意图注解代码块内部任意位置，右键选择**CodeGenie > Add Intent Plugin**，生成的意图注解插件将注册到小艺智能平台中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/VBK8_6MZSkyXiSpZ4hjjoA/zh-cn_image_0000002821823209.png?HW-CC-KV=V1&HW-CC-Date=20261217T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=705DFEFDBDA04D1E00719C241A9A377325CEAEF2F2D25186A8AF6C1E021371CA "单击放大")
3. 在DevEco Studio菜单栏点击**View > Tool Windows > Application Agent** ，打开内嵌的小艺智能平台新建智能体和添加插件。
