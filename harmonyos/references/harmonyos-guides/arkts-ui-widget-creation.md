---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-widget-creation
title: 创建ArkTS卡片
breadcrumb: 指南 > 应用框架 > Form Kit（卡片开发服务） > ArkTS卡片开发（推荐） > 创建ArkTS卡片
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:00+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:c3a26d491469ea1d87c6256aa2f14cae777485d9449f6e5f826de877033f1305
---

ArkTS卡片有两种创建卡片包的方式。开发者在开发过程中任选其一即可。

方式一：卡片和应用共包方式，创建步骤请参考[共包方式创建卡片](arkts-ui-widget-creation.md#方式一共包方式创建卡片)，此时卡片UI和应用代码在一个module内，最终编译产物也在同一个HAP包内。

方式二：独立卡片包方式，创建步骤请参考[独立包方式创建卡片](arkts-ui-widget-creation.md#方式二独立包方式创建卡片)，此时卡片UI和应用代码在不同module内，最终编译产物分为卡片包和应用包。从API version 20开始支持。

ArkTS卡片创建完成，在开发卡片过程中，支持对卡片进行[实时预览](ide-service-widget.md#section18171652015)。

## 方式一：共包方式创建卡片

### 创建步骤

**1. 新建工程**

在DevEco Studio中，选择创建Application或Atomic Service工程，这两种都支持创建卡片。工程创建指导具体请参考[创建一个新的工程](ide-create-new-project.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/nLqHEGuASdaLUT8Hu5XsWg/zh-cn_image_0000002815738186.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=C165DEE3EBED2A377E740C2C3E687B66350B39C7C314286E68AFCA65B36E12AF)

**说明** 

基于不同版本的DevEco Studio，请以实际界面为准。

**2. 新建卡片**

在已有的应用工程中，右键新建ArkTS卡片，具体操作如下。

* 选中entry目录单击右键选择【New】->【Service Widget】->【Dynamic Widget】。在API 10及以上 Stage模型的工程中，开发者可通过Service Widget菜单直接选择创建动态卡片（Dynamic Widget）或静态卡片（Static Widget）。创建卡片后，也可在卡片的[form\_config.json配置文件](arkts-ui-widget-configuration.md#配置文件字段说明)中，通过isDynamic参数修改卡片类型：isDynamic置空或赋值为“true”，则该卡片为[动态卡片](arkts-form-overview.md#动态卡片)；isDynamic赋值为"false"，则该卡片为[静态卡片](arkts-form-overview.md#静态卡片)。静态卡片和动态卡片切换之后用户交互实现也需要修改，具体参考ArkTS卡片概述中的[动态卡片](arkts-form-overview.md#动态卡片)和[静态卡片](arkts-form-overview.md#静态卡片)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/w70_EmmJSwObAWI94y1wQQ/zh-cn_image_0000002815578216.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=674E8907E3E238D355321C8060D87F7CD7995FF5DFC8141849333F97803A95C1)
* 选择模板后，点击【Next】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/subdIPF-RuKtp_FwqUgtIw/zh-cn_image_0000002843857959.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B2AEF70F8A1C5EDC2E26A8618596ABD7515751F0D473A1B1098F99487438C7A)
* 在选择卡片的开发语言类型（Language）时，选择ArkTS选项。选择卡片支持的外观规格（Support dimension）时，选择期望的卡片尺寸，然后选择默认的外观规格（Default dimension），最后点击“Finish”，即可完成ArkTS卡片创建。详细的卡片外观规格可参考[form\_config.json](arkts-ui-widget-configuration.md#配置文件字段说明)配置文件，后续也可以在form\_config.json配置文件中修改卡片规格。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/jrTWM4RWTFat9E8PVU2e3w/zh-cn_image_0000002843777977.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=B22F38ACE6FC02B4481F5AA1C6B45141AD53822BAC23A33821CF1E7B49692CAE)

  建议根据实际使用场景命名卡片，ArkTS卡片创建完成后，工程中会新增如下卡片相关文件：卡片生命周期管理文件（EntryFormAbility.ets）、卡片页面文件（WidgetCard.ets）和卡片配置文件（form\_config.json）。填写卡片配置之后点击【Finish】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/5IfS4O-FTUui_5PKDOuuvg/zh-cn_image_0000002815738188.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=F87CAB6B619E54C5813D15B9E916C2CF49A71186692F9CF35D8587981DFBE470)

### 工程结构介绍

**图1** ArkTS卡片工程目录、相关模块

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/lWtsHZSaSbmocHdof6d7zg/zh-cn_image_0000002815578218.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE2F5437F8AA821CCE6409F899FC66AC436338AD8DC927145A18AA378C949A52)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/Dsha4oMfST22duOuUw8BeQ/zh-cn_image_0000002815738186.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=7870DE22190C8CCA5487525E8CC6B7EE60D644590D25D423532B8A5FAB3DA5DD)

**说明** 

基于不同版本的DevEco Studio，请以实际界面为准。

**2. 新建卡片**

* 选中entry目录单击右键选择【New】->【Service Widget】->【Dynamic Widget(Standalone)】。在Service Widget菜单可直接选择创建独立包的动态卡片（Dynamic Widget(standalone)）或静态卡片（Static Widget(standalone)）。创建服务卡片后，也可以在卡片的[form\_config.json配置文件](arkts-ui-widget-configuration.md#配置文件字段说明)中，通过isDynamic参数修改卡片类型：isDynamic置空或赋值为“true”，则该卡片为[动态卡片](arkts-form-overview.md#动态卡片)；isDynamic赋值为"false"，则该卡片为[静态卡片](arkts-form-overview.md#静态卡片)。静态卡片和动态卡片切换之后用户交互实现也需要修改，具体参考ArkTS卡片概述中的[动态卡片](arkts-form-overview.md#动态卡片)和[静态卡片](arkts-form-overview.md#静态卡片)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/VF6J3JsFTHOy3QxuokUOpg/zh-cn_image_0000002843857961.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=F578D8E5594258E8ED2F79FB0D5FD392B8535B881BE6011997F16181861CD798)
* 选择模板后，点击【Next】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/lLkw4mmyTZOWtzfZ2aFfFg/zh-cn_image_0000002843857959.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CEA3899D2FBB9CDD5EDAB72464FD9C3B413CF8F8BCD98148D7F31B6BA8D5687)
* 填写卡片配置之后点击【Finish】。卡片创建成功后，entry包中包含应用和卡片后端能力；library包中包含卡片UI侧能力。entry模块下的module.json5配置文件中的formWidgetModule字段需关联library模块，library模块下的module.json5配置文件中的formExtensionModule字段需关联entry模块，以实现卡片包和应用包相互关联。创建完成后，会自动生成配置文件并配置，后续也可以按照[卡片配置文件](arkts-ui-widget-configuration.md)修改配置。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/ztnNXmIyQoWapMaEd69zHw/zh-cn_image_0000002843777979.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=788EB2B4BBE7F88A7C1F91F9ACC2DD4E3FB1B1F03634F34C1CCFFE8A0CF24237)

### 工程结构介绍

独立卡片包与卡片共包方式创建卡片，仅工程结构存在差异，生成的文件是一致的，各文件具体内容请参考[共包方式工程结构介绍](arkts-ui-widget-creation.md#工程结构介绍)。

**图2** 独立卡片包工程目录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/jbg5W-S-TZCbU1PppH063A/zh-cn_image_0000002815738190.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ADE11B4FA774E8464E2B14AC798EA4C56D3A8DBE9FB4B9F3405D33C1C2CD4CC)

**说明** 

独立卡片包中应用包和卡片包为2个独立模块，因此需要关注同时安装的应用包和卡片包版本号一致。
