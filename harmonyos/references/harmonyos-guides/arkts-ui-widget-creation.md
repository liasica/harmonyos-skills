---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-widget-creation
title: 创建ArkTS卡片
breadcrumb: 指南 > 应用框架 > Form Kit（卡片开发服务） > ArkTS卡片开发（推荐） > 创建ArkTS卡片
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:15+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:0ff8e24e48000803cab0b01c11b4cbc249257976c7764792e52166bdb3d9401a
---

ArkTS卡片有两种创建卡片包的方式。开发者在开发过程中任选其一即可。

方式一：卡片和应用共包方式，创建步骤请参考[共包方式创建卡片](arkts-ui-widget-creation.md#方式一共包方式创建卡片)，此时卡片UI和应用代码在一个module内，最终编译产物也在同一个HAP包内。

方式二：独立卡片包方式，创建步骤请参考[独立包方式创建卡片](arkts-ui-widget-creation.md#方式二独立包方式创建卡片)，此时卡片UI和应用代码在不同module内，最终编译产物分为卡片包和应用包。从API version 20开始支持。

ArkTS卡片创建完成，在开发卡片过程中，支持对卡片进行[实时预览](ide-service-widget.md#section18171652015)。

## 方式一：共包方式创建卡片

### 创建步骤

**1. 新建工程**

在DevEco Studio中，选择创建Application或Atomic Service工程，这两种都支持创建卡片。工程创建指导具体请参考[创建一个新的工程](ide-create-new-project.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/A_RgHWm4QpiyscXmGXk6vA/zh-cn_image_0000002834465295.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ABF01487266E2F6A7E2A83F1B961F8A94AFEB1E4EF2F2876C93BE271D907FD2)

**说明** 

基于不同版本的DevEco Studio，请以实际界面为准。

**2. 新建卡片**

在已有的应用工程中，右键新建ArkTS卡片，具体操作如下。

* 选中entry目录单击右键选择【New】->【Service Widget】->【Dynamic Widget】。在API 10及以上 Stage模型的工程中，开发者可通过Service Widget菜单直接选择创建动态卡片（Dynamic Widget）或静态卡片（Static Widget）。创建卡片后，也可在卡片的[form\_config.json配置文件](arkts-ui-widget-configuration.md#配置文件字段说明)中，通过isDynamic参数修改卡片类型：isDynamic置空或赋值为“true”，则该卡片为[动态卡片](arkts-form-overview.md#动态卡片)；isDynamic赋值为"false"，则该卡片为[静态卡片](arkts-form-overview.md#静态卡片)。静态卡片和动态卡片切换之后用户交互实现也需要修改，具体参考ArkTS卡片概述中的[动态卡片](arkts-form-overview.md#动态卡片)和[静态卡片](arkts-form-overview.md#静态卡片)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/4Kk51-YtTC-zEW_P4B1I4g/zh-cn_image_0000002806145546.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=32F10F0C436FDB5C0C6B06B7AC933EA717BD1472217C541C6FD51CD12B39AE5D)
* 选择模板后，点击【Next】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/Jxy4OAzAQw-bbVE_EeT1Hg/zh-cn_image_0000002834385303.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=473A2C04FBD6212C71C105126FAA25AE324E92A3EEAF600D31477A092427C653)
* 在选择卡片的开发语言类型（Language）时，选择ArkTS选项。选择卡片支持的外观规格（Support dimension）时，选择期望的卡片尺寸，然后选择默认的外观规格（Default dimension），最后点击“Finish”，即可完成ArkTS卡片创建。详细的卡片外观规格可参考[form\_config.json](arkts-ui-widget-configuration.md#配置文件字段说明)配置文件，后续也可以在form\_config.json配置文件中修改卡片规格。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/l6NnuFsNSJKUClZjRE1xWg/zh-cn_image_0000002805985614.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FEE2EE7BFC751CA87A8532C68FA91B46533DC77F94F6C3210A7C4CE4F4136B7)

  建议根据实际使用场景命名卡片名称，ArkTS卡片创建完成后，工程中会新增如下卡片相关文件：卡片生命周期管理文件（EntryFormAbility.ets）、卡片页面文件（WidgetCard.ets）和卡片配置文件（form\_config.json）。填写卡片配置之后点击【Finish】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/VUKRvVW2QKWF1nF-0hizCQ/zh-cn_image_0000002834465297.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=026EB0F522DBECFEC6A62941C15616FDDE1A8EB845C2D54CC994C70AF7DA3F14)

### 工程结构介绍

**图1** ArkTS卡片工程目录、相关模块

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/Z1ibHz9YSVKS0Hqd3np5xg/zh-cn_image_0000002806145548.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=805537BAC58D08E58CD3AAEF0956EE40AE7A5934435FE5DCBB2E0170BAEB72CD)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/MAcB8BE7TPetEqd9C9jfyQ/zh-cn_image_0000002834465295.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD513BFD6B39856181159A1F9BFFF021FD29A3DC00504CE1CC1B042E367E7314)

**说明** 

基于不同版本的DevEco Studio，请以实际界面为准。

**2. 新建卡片**

* 选中entry目录单击右键选择【New】->【Service Widget】->【Dynamic Widget(Standalone)】。在Service Widget菜单可直接选择创建独立包的动态卡片（Dynamic Widget(standalone)）或静态卡片（Static Widget(standalone)）。创建服务卡片后，也可以在卡片的[form\_config.json配置文件](arkts-ui-widget-configuration.md#配置文件字段说明)中，通过isDynamic参数修改卡片类型：isDynamic置空或赋值为“true”，则该卡片为[动态卡片](arkts-form-overview.md#动态卡片)；isDynamic赋值为"false"，则该卡片为[静态卡片](arkts-form-overview.md#静态卡片)。静态卡片和动态卡片切换之后用户交互实现也需要修改，具体参考ArkTS卡片概述中的[动态卡片](arkts-form-overview.md#动态卡片)和[静态卡片](arkts-form-overview.md#静态卡片)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/SRGV6Ov2T_GIddGLjzKkSA/zh-cn_image_0000002834385305.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=D16FDB1834EDCB7AAB4683E3B5ACFA25CAE358FEFD282C932A2912AE33A9DC33)
* 选择模板后，点击【Next】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/t1-XWKbZTNibhXStQDj7jQ/zh-cn_image_0000002834385303.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9566B890B709372A5CA5263EE9B47A01688CD00F82C92490E834388E29DCEC6)
* 填写卡片配置之后点击【Finish】。卡片创建成功后，entry包中包含应用和卡片后端能力；library包中包含卡片UI侧能力。entry模块下的module.json5配置文件中的formWidgetModule字段需关联library模块，library模块下的module.json5配置文件中的formExtensionModule字段需关联entry模块，以实现卡片包和应用包相互关联。创建完成后，会自动生成配置文件并配置，后续也可以按照[卡片配置文件](arkts-ui-widget-configuration.md)修改配置。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/cXYs6rm4QraPe45YS7Ua0A/zh-cn_image_0000002805985616.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=128404BFE4178790A67A9389AF0A96EB7BC0A78C4DF5A718BC963A9A52ACE2EC)

### 工程结构介绍

独立卡片包与卡片共包方式创建卡片，仅工程结构存在差异，生成的文件是一致的，各文件具体内容请参考[共包方式工程结构介绍](arkts-ui-widget-creation.md#工程结构介绍)。

**图2** 独立卡片包工程目录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/UJMiBMvuT1G4-2VGxtRg0A/zh-cn_image_0000002834465299.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C8B4CF2F4B5CC444A308FF4BC0DB7F699465DFE9FEBE950B290A9BEEE413FF6)

**说明** 

独立卡片包中应用包和卡片包为2个独立模块，因此需要关注同时安装的应用包和卡片包版本号一致。
