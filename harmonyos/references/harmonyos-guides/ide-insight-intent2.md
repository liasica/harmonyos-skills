---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-intent2
title: 意图装饰器生成和小艺智能体创建
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 意图装饰器生成和小艺智能体创建
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:56+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:3e1dd3129161aa3c886e0c1c981eb6de8c7aad354db6b07ec0d308b73d4501bf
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/BsKDP73QSZ69lPlKanyvoQ/zh-cn_image_0000002821823203.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=08AF5C70558A136C10F764DA7C6A5422F800DD20ADEF9445BE8E86BE5DA86B7D "单击放大")
2. 在class头部或内部位置，右键选择 **CodeGenie > Insight Intent > Link Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/DMyaZHh_S5uO0JcQ0A5cCA/zh-cn_image_0000002792863288.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=51ED507E592D1FC827ED8CE0D031DD07371635AA689EB32DC021488321F79885 "单击放大")
3. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/LseIC1e8SdmPpHSiCIN4fQ/zh-cn_image_0000002821823195.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C2D53343ABD704341F490C247AE677B27D6DC58879AE006CEEE79E93BCBA73C "单击放大")
4. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在class上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/MRPB96NRTguXN_iHJEkIgw/zh-cn_image_0000002821823201.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=07EA43A22D3BE14D2B501BBF99EE53C7F4F18300CB6BED63EF24D01B49A14A3E "单击放大")

### @InsightIntentPage装饰器

基于组件导航（Navigation）的子页面使用，@Component和struct需成对出现。

1. 在@Component头部\struct结构体内部\选中整个结构体区域，点击**右键 > CodeGenie > Insight Intent > Page Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/nMCPNrAnT3e537tskKDqqQ/zh-cn_image_0000002821743211.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=31568D83BA7C935E80FB71D05927FF140DC0E05BFFA822330E06DC579D0CBDC0 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/-if_M1kBQOKTLoRuQoRNkQ/zh-cn_image_0000002793023260.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=A89D838CDCF9624BACA686F4AB4A3A640B1B2D348E04657A579A972840F0FD74 "单击放大")
3. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在@Entry上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/q7Tz5j0kT-CVaRz9uUdzXA/zh-cn_image_0000002792863302.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CFBBCAF479DB8EB2962D16C5E646A35B9BB5980290EF388FC24A34E5D28950B "单击放大")

### @InsightIntentFunction装饰器

1. 在类中静态方法区域，右键选择 **CodeGenie > Insight Intent > Function Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/ZZkQc7d2T0iT9rN14dMirA/zh-cn_image_0000002792863300.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F7AC8C537D05E9B4D6028934F5DB66F909EB70E523DEDD71B664DCC4359CE2D "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/di-OmjMNRw-7lH0nnrKN_A/zh-cn_image_0000002793023246.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=D99AD085173043D3C6E2953F504CFFB8B5192153559EBE772F873058FE3BCD73 "单击放大")
3. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在class上方插入@InsightIntentFunction，在class内部插入@InsightIntentFunctionMethod生成内容。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/G42rJuUGR2aYJdtYTyNvxg/zh-cn_image_0000002821743195.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=786B2B422F9FBA0A94C6EEFCA2282180F8501814722AB0E7BB324EF7C9B24E36 "单击放大")

### @InsightIntentForm装饰器

1. 基于FormExtensionAbility使用，在继承FormExtensionAbility的class头部或内部，右键选择**CodeGenie > Insight Intent > Form Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/0DBYBge0Qo69GFXDHrZpFQ/zh-cn_image_0000002792863290.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB881B9E8C6B9421D754487916F244F4FFAB5AAE69A3790FDBFCC1B0A775C247 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/JOZN8jFPSKigk4IU8pvgKA/zh-cn_image_0000002821743205.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D5AEA492094ED05956205F8CB1D1FE69B876D438A899D827DBB22258224A1CA "单击放大")
3. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/so9W9XQgT5OYPh-II2fP3A/zh-cn_image_0000002821743213.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=18C66DC90D53BDB7E0E73DF825668BF64C3D12276AB08118FDA6CA393BE6A32F "单击放大")

### @InsightIntentEntry装饰器

1. 基于InsightIntentEntryExecutor使用，在直接继承InsightIntentEntryExecutor的class头部或内部，右键选择**CodeGenie > Insight Intent > Entry Insight Intent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/vOBzTGm8T825_QVJ1ZUSyA/zh-cn_image_0000002821743197.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=E00FB85EF5895AC4EB644ECE28A24C5105B6AD40027C68D986C29921F1F6F941 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/rIaWiNeARtuxvVOer-myOA/zh-cn_image_0000002793023254.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=D200CB83C452477E74EAAF5CB77C724DC3B64D38DA7E3175808899B4F84726F0 "单击放大")
3. 生成结果后，点击对话框中生成代码块右上方的**插入**按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/7nu0BNeETy6blRejrQbZrQ/zh-cn_image_0000002792863306.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7002973278530AF118F9F8B39C487FF67A72B6CF17221E5A0F4C4A6D7D59615 "单击放大")

## 生成意图插件和创建小艺智能体

1. 点击DevEco Studio右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/zgL44kPLRIOxKIOCzqru-Q/zh-cn_image_0000002793023258.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2D1BBAED199ACD4F7A425ED81B5736F68733E76C5151714B0176EFF0A7B3D87)图标登录个人账号，再切换至个人所在的团队账号。

   **说明** 

   * 个人账号需要完成实名认证。
   * 如下企业开发者账号为某团队账号名称，仅供参考。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/mFUFwjFMSE26CBhViGgDBg/zh-cn_image_0000002821743215.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=9982C8473D1C2A0DC7DAB34F7CEC131CB6ACD1180D5C8757EE12EDAD85FE934A)
2. 在意图注解代码块内部任意位置，右键选择**CodeGenie > Add Intent Plugin**，生成的意图注解插件将注册到小艺智能平台中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/P3iVKMWWSr-0QMI7r3Ktiw/zh-cn_image_0000002821823209.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC4F3AFD3DEFBCFF9143FCCA98621DD3A11A28F78F3DF8FDE04BDDEDEC71F81A "单击放大")
3. 在DevEco Studio菜单栏点击**View > Tool Windows > Application Agent** ，打开内嵌的小艺智能平台新建智能体和添加插件。
