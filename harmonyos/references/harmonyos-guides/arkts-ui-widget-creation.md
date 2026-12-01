---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-widget-creation
title: 创建ArkTS卡片
breadcrumb: 指南 > 应用框架 > Form Kit（卡片开发服务） > ArkTS卡片开发（推荐） > 创建ArkTS卡片
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:32+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:be80a8926a7528e7cc4df2ca441608f93ece9c7d750964fc5010149ac521f59f
---

ArkTS卡片有两种创建卡片包的方式。开发者在开发过程中任选其一即可。

方式一：卡片和应用共包方式，创建步骤请参考[共包方式创建卡片](arkts-ui-widget-creation.md#方式一共包方式创建卡片)，此时卡片UI和应用代码在一个module内，最终编译产物也在同一个HAP包内。

方式二：独立卡片包方式，创建步骤请参考[独立包方式创建卡片](arkts-ui-widget-creation.md#方式二独立包方式创建卡片)，此时卡片UI和应用代码在不同module内，最终编译产物分为卡片包和应用包。从API version 20开始支持。

ArkTS卡片创建完成，在开发卡片过程中，支持对卡片进行[实时预览](ide-service-widget.md#section18171652015)。

## 方式一：共包方式创建卡片

### 创建步骤

**1. 新建工程**

在DevEco Studio中，选择创建Application或Atomic Service工程，这两种都支持创建卡片。工程创建指导具体请参考[创建一个新的工程](ide-create-new-project.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/J7yXqm8CRVi8kqguoghj8A/zh-cn_image_0000002797991934.png?HW-CC-KV=V1&HW-CC-Date=20261201T091932Z&HW-CC-Expire=31536000000&HW-CC-Sign=093B68DDBAA8D9425EF46C124E9D15783BE86473ADC5CCCA9614F16A5A1F426C)

**说明** 

基于不同版本的DevEco Studio，请以实际界面为准。

**2. 新建卡片**

在已有的应用工程中，右键新建ArkTS卡片，具体操作如下。

* 选中entry目录单击右键选择【New】->【Service Widget】->【Dynamic Widget】。在API 10及以上 Stage模型的工程中，开发者可通过Service Widget菜单直接选择创建动态卡片（Dynamic Widget）或静态卡片（Static Widget）。创建卡片后，也可在卡片的[form\_config.json配置文件](arkts-ui-widget-configuration.md#配置文件字段说明)中，通过isDynamic参数修改卡片类型：isDynamic置空或赋值为“true”，则该卡片为[动态卡片](arkts-form-overview.md#动态卡片)；isDynamic赋值为"false"，则该卡片为[静态卡片](arkts-form-overview.md#静态卡片)。静态卡片和动态卡片切换之后用户交互实现也需要修改，具体参考ArkTS卡片概述中的[动态卡片](arkts-form-overview.md#动态卡片)和[静态卡片](arkts-form-overview.md#静态卡片)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/yNntSaW9Q_K9WkvQvt2Bqw/zh-cn_image_0000002826631805.png?HW-CC-KV=V1&HW-CC-Date=20261201T091932Z&HW-CC-Expire=31536000000&HW-CC-Sign=71ACD5A8CE2BC9440BCE7E2F89E5F556B009D06E3944914EC6DE1171FB9E561A)
* 选择模板后，点击【Next】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/ZjOQ_3j8RKiD3LGUsB68JQ/zh-cn_image_0000002826511865.png?HW-CC-KV=V1&HW-CC-Date=20261201T091932Z&HW-CC-Expire=31536000000&HW-CC-Sign=4535FAD0E3908F39F37878CD874FD1E6B704B86697A033FB46FEB6D06D3A9AD6)
* 在选择卡片的开发语言类型（Language）时，选择ArkTS选项。选择卡片支持的外观规格（Support dimension）时，选择期望的卡片尺寸，然后选择默认的外观规格（Default dimension），最后点击“Finish”，即可完成ArkTS卡片创建。详细的卡片外观规格可参考[form\_config.json](arkts-ui-widget-configuration.md#配置文件字段说明)配置文件，后续也可以在form\_config.json配置文件中修改卡片规格。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/aIMjAm7uRCapxnlfrs3Cbw/zh-cn_image_0000002798151866.png?HW-CC-KV=V1&HW-CC-Date=20261201T091932Z&HW-CC-Expire=31536000000&HW-CC-Sign=F66B4CC3CE793E660251E632A9F769A2AA985B0BB63E2376B6C2D6F5746757E2)

  建议根据实际使用场景命名卡片名称，ArkTS卡片创建完成后，工程中会新增如下卡片相关文件：卡片生命周期管理文件（EntryFormAbility.ets）、卡片页面文件（WidgetCard.ets）和卡片配置文件（form\_config.json）。填写卡片配置之后点击【Finish】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/a3SiY2qpSKW9yvyt0OsmkA/zh-cn_image_0000002797991938.png?HW-CC-KV=V1&HW-CC-Date=20261201T091932Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE5ECD82039289673579741D31B4B829DF284EEB2F465266F54E27A92D9F5459)

### 工程结构介绍

**图1** ArkTS卡片工程目录、相关模块

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/0Qcxsv8sQyiPQp9jjNfocQ/zh-cn_image_0000002826631807.png?HW-CC-KV=V1&HW-CC-Date=20261201T091932Z&HW-CC-Expire=31536000000&HW-CC-Sign=99469C2464E3439339A06018A1140B3B207F66A0A2A4341693CFA77556E1514C)

* [FormExtensionAbility](../harmonyos-references/js-apis-app-form-formextensionability.md)：卡片扩展模块，提供卡片创建、销毁、刷新等生命周期回调。
* [FormExtensionContext](../harmonyos-references/js-apis-inner-application-formextensioncontext.md)：FormExtensionAbility的上下文环境，提供FormExtensionAbility具有的接口和能力。
* [formProvider](../harmonyos-references/js-apis-app-form-formprovider.md)：提供了获取卡片信息、更新卡片、设置卡片更新时间等能力。
* [formInfo](../harmonyos-references/js-apis-app-form-forminfo.md)：提供了卡片信息和状态等相关类型和枚举。
* [formBindingData](../harmonyos-references/js-apis-app-form-formbindingdata.md)：提供卡片数据绑定的能力，包括FormBindingData对象的创建、相关信息的描述。
* [页面布局（WidgetCard.ets）](arkts-ui-widget-page-overview.md)：基于ArkUI提供卡片UI开发能力。

  + [ArkTS卡片通用能力](arkts-ui-widget-page-overview.md#arkts卡片支持的页面能力)：提供了能在ArkTS卡片中使用的组件、属性和API。
  + [ArkTS卡片特有能力](arkts-ui-widget-event-overview.md)：postCardAction用于卡片内部和提供方应用间的交互，仅在卡片中可以调用。
* [卡片配置](arkts-ui-widget-configuration.md)：包含FormExtensionAbility的配置和卡片的配置。

  + 在[module.json5配置文件](module-configuration-file.md)中的extensionAbilities标签下，配置FormExtensionAbility相关信息。
  + 在resources/base/profile/目录下的[form\_config.json](arkts-ui-widget-configuration.md#配置文件字段说明)配置文件中，配置卡片（WidgetCard.ets）相关信息。

## 方式二：独立包方式创建卡片

### 创建步骤

**1. 新建工程**

在DevEco Studio中，选择创建Application或Atomic Service工程，这两种都支持创建卡片。工程创建指导具体请参考[创建一个新的工程](ide-create-new-project.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/_IuzkhdeQViMqgo09UjHrQ/zh-cn_image_0000002797991934.png?HW-CC-KV=V1&HW-CC-Date=20261201T091932Z&HW-CC-Expire=31536000000&HW-CC-Sign=4203C641441DE934467D0D2B0E795384A3E4FAE4C484F81386469C3DA029076E)

**说明** 

基于不同版本的DevEco Studio，请以实际界面为准。

**2. 新建卡片**

* 选中entry目录单击右键选择【New】->【Service Widget】->【Dynamic Widget(Standalone)】。在Service Widget菜单可直接选择创建独立包的动态卡片（Dynamic Widget(standalone)）或静态卡片（Static Widget(standalone)）。创建服务卡片后，也可以在卡片的[form\_config.json配置文件](arkts-ui-widget-configuration.md#配置文件字段说明)中，通过isDynamic参数修改卡片类型：isDynamic置空或赋值为“true”，则该卡片为[动态卡片](arkts-form-overview.md#动态卡片)；isDynamic赋值为"false"，则该卡片为[静态卡片](arkts-form-overview.md#静态卡片)。静态卡片和动态卡片切换之后用户交互实现也需要修改，具体参考ArkTS卡片概述中的[动态卡片](arkts-form-overview.md#动态卡片)和[静态卡片](arkts-form-overview.md#静态卡片)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/HyF7hwtWSI-oerqoRAHvDQ/zh-cn_image_0000002826511867.png?HW-CC-KV=V1&HW-CC-Date=20261201T091932Z&HW-CC-Expire=31536000000&HW-CC-Sign=E966F12BF79577A9CF3A0EEDCF592A3827E1C1CC286FE37ACFB6E9F2CF379CFC)
* 选择模板后，点击【Next】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/cnbZhKy2QSeaccTgNmi9EA/zh-cn_image_0000002826511865.png?HW-CC-KV=V1&HW-CC-Date=20261201T091932Z&HW-CC-Expire=31536000000&HW-CC-Sign=028E4158ABE0F153F7604132C8F041513CBAC91CFFDD36FC860FF61E37FA92F5)
* 填写卡片配置之后点击【Finish】。卡片创建成功后，entry包中包含应用和卡片后端能力；library包中包含卡片UI侧能力。entry模块下的module.json5配置文件中的formWidgetModule字段需关联library模块，library模块下的module.json5配置文件中的formExtensionModule字段需关联entry模块，以实现卡片包和应用包相互关联。创建完成后，会自动生成配置文件并配置，后续也可以按照[卡片配置文件](arkts-ui-widget-configuration.md)修改配置。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/FpmVOMdNQMWnxmbVG4ZEag/zh-cn_image_0000002798151868.png?HW-CC-KV=V1&HW-CC-Date=20261201T091932Z&HW-CC-Expire=31536000000&HW-CC-Sign=4102E050D5B711D05AA63B9A01325DC1EFF69199B005382E37A92C064AA249F4)

### 工程结构介绍

独立卡片包与卡片共包方式创建卡片，仅工程结构存在差异，生成的文件是一致的，各文件具体内容请参考[共包方式工程结构介绍](arkts-ui-widget-creation.md#工程结构介绍)。

**图2** 独立卡片包工程目录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/D09Fu6Q2QaWWvFe7teFpIw/zh-cn_image_0000002797991940.png?HW-CC-KV=V1&HW-CC-Date=20261201T091932Z&HW-CC-Expire=31536000000&HW-CC-Sign=73A5A82671909759FF62485BCA3ACE2B62FC6D5D076769D6B0E542AEBCE92848)

**说明** 

独立卡片包中应用包和卡片包为2个独立模块，因此需要关注同时安装的应用包和卡片包版本号一致。
