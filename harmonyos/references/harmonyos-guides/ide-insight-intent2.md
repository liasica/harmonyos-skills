---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-intent2
title: 意图装饰器生成和小艺智能体创建
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 意图装饰器生成和小艺智能体创建
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:45+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:64f470622d428c0cfd7ff31a70dc1f318e1b397746c3058cd7bac849dc5a9455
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/-DvyiuK7T3yUf8ul2r_GLg/zh-cn_image_0000002821823203.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=B863530174937772FD223389757B853596C05BA5CA001D63E87B562DEE0AD272 "单击放大")
2. 在class头部或内部位置，右键选择 **CodeGenie > Insight Intent > Link Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/RTxdWETxQ_S3OEIChMpyAw/zh-cn_image_0000002792863288.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F9AEEC59117075DE265578FD61FD9FC6C21B7985A794541FDEF0A4C34CF4824 "单击放大")
3. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/TOaTNHnwTOqtbId_mGp1XQ/zh-cn_image_0000002821823195.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=F14BEE1D4B46A01D289FDA9DBD3F6005EDF19879392BCCF2BC244F786B81DB13 "单击放大")
4. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在class上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/dskaa4N8R5SF5l_8X-cIVw/zh-cn_image_0000002821823201.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=B30D9BA192926545CA55E925B5FA8366C916F4310149F698D4B4DE5748EC3424 "单击放大")

### @InsightIntentPage装饰器

基于组件导航（Navigation）的子页面使用，@Component和struct需成对出现。

1. 在@Component头部\struct结构体内部\选中整个结构体区域，点击**右键 > CodeGenie > Insight Intent > Page Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/_ojxGglzTNGZqH48BvAqmg/zh-cn_image_0000002821743211.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E8F7847EE1A9D4B4BB58EFDDFA058B58F97BF5CD60FECD7311C9773E8F3BD58 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/1KtO4-qaTOOI-0R3oV2wLQ/zh-cn_image_0000002793023260.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=42B464C188C799B665E13C5BA78848A3516CB00A374FC0DC2502E41C3D39B3A0 "单击放大")
3. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在@Entry上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/G261csm5SLmwppXQxsHD1g/zh-cn_image_0000002792863302.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AD5537ADBD003736B3AF4E5E45C660B213F3C9ADDF63EAC6C1930401B54E0FB "单击放大")

### @InsightIntentFunction装饰器

1. 在类中静态方法区域，右键选择 **CodeGenie > Insight Intent > Function Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/X-lDL20NRXWokL7Aw5jKfQ/zh-cn_image_0000002792863300.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=313DEADE21C08124F9C4B057C64ACDC5A331E08D5B9C7DD3A093ADC449E3336D "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/8sWn8eh4TyuNAJa6yiyR6w/zh-cn_image_0000002793023246.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DC38DD2281E25ED13845A882E93640FEB008AE571BF35DD8CA0CDAE446163CA "单击放大")
3. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在class上方插入@InsightIntentFunction，在class内部插入@InsightIntentFunctionMethod生成内容。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/HhvhSW-4S4WkgLh93_TxGg/zh-cn_image_0000002821743195.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=51C990B4EE13ED0B7CC3525CA930A0D55A1715701BCAC8EA2C03A6374C479C14 "单击放大")

### @InsightIntentForm装饰器

1. 基于FormExtensionAbility使用，在继承FormExtensionAbility的class头部或内部，右键选择**CodeGenie > Insight Intent > Form Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/Z97wGFM-QI-CgnVp_-Nf2Q/zh-cn_image_0000002792863290.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3CBD2EBBBD9168156620CF2A14BA91151CB194334217D82E785785FC14186E0 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/KqH6BdDGS1Gvua1Nl7ywLA/zh-cn_image_0000002821743205.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E23E48F46C55E0A6AE607415232F3E01BA51C3A64646A2ACB473DB6FAFAB03F "单击放大")
3. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/Z6nTObcrQ0qpazaaqq2dyA/zh-cn_image_0000002821743213.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=4785B5F13EE4046B50507745960E8B178703A2AB48C4B0A270D2DBAA0A06A5F6 "单击放大")

### @InsightIntentEntry装饰器

1. 基于InsightIntentEntryExecutor使用，在直接继承InsightIntentEntryExecutor的class头部或内部，右键选择**CodeGenie > Insight Intent > Entry Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/jeLYK2tcTuGUR2hSApIw5w/zh-cn_image_0000002821743197.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BD0A631183AA8296C8FDD02100D7836C368F6EE88D186225AB71EAB2C4A7500 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/nZuvh-qyTSWHsMe06CV2rA/zh-cn_image_0000002793023254.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD3547AA08A279279A170487AFF65694224D498D0154E5D56241FF76E73C6892 "单击放大")
3. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/MNFWafdZTXS1SlkeYWNCqw/zh-cn_image_0000002792863306.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCAE5303A6F8570FF9348FB7F273A3C78A755FC613173633432F24930472B608 "单击放大")

## 生成意图插件和创建小艺智能体

1. 点击DevEco Studio右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/NXzBx5BYSjC4jp5tzNNLOg/zh-cn_image_0000002793023258.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAB68192904C14CECD2DE0E97D96EF83C62511BD7DA51E1FA2D9E80BFC1FF9FF)图标登录个人账号，再切换至个人所在的团队账号。

   **说明** 

   * 个人账号需要完成实名认证。
   * 如下企业开发者账号为某团队账号名称，仅供参考。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/lBRr8RA2S42KOpIuXjPnUw/zh-cn_image_0000002821743215.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ECA9F4E2A56AB279E75F12C88A67FEEAD76D1C7091600B87D369A07D53FA0C6)
2. 在意图注解代码块内部任意位置，右键选择**CodeGenie > Add Intent Plugin**，生成的意图注解插件将注册到小艺智能平台中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/y8vKBnASRy-GCvDUEU0R8g/zh-cn_image_0000002821823209.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BA9B15871B012D622E278E89F93BBF09F6BAF1AE6912965E4387394163A2579 "单击放大")
3. 在DevEco Studio菜单栏点击**View > Tool Windows > Application Agent** ，打开内嵌的小艺智能平台新建智能体和添加插件。
