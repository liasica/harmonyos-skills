---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui-ui-standby-form-development
title: ArkTS待机屏保卡片
breadcrumb: 指南 > 应用框架 > Form Kit（卡片开发服务） > ArkTS卡片开发（推荐） > ArkTS卡片提供方开发指导 > ArkTS待机屏保卡片
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:16+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:70f6cb86c6bce03f95541cc02d1ab5e861867773c95ee8f8684e48839e3319e0
---

从API version 23开始，Form Kit提供在设备待机屏保界面（即横屏充电锁屏状态下显示的界面）上显示卡片的能力，用以展示重要信息，旨在待机下也可陪伴用户。待机屏保卡片用于展示天气、日历等信息，并支持用户个性化定制。

本文介绍了待机屏保卡片的使用步骤、约束限制，并给出开发指导。

**说明** 

在待机屏保界面下默认为深色模式不会跟随系统。

## 亮点/特征

* 丰富待机显示，提供个性美观的待机显示页面，打造全场景、个性化的“百变”心灵陪伴。
* 提供情感陪伴和情绪价值，在工作的时候，日程待办，提升工作效率；在学习的时候，作为时钟摆台，陪伴学习。

## 约束和限制

1. 待机屏保卡片只支持 2\*2尺寸的卡片。
2. 待机屏保卡片不推荐展示用户个人隐私敏感数据。
3. 待机屏保卡片有明确的UX设计规范。具体请参考设计指南中的[待机屏保](../doccenter-ux-design/system-features-service-widget-0000002087671904.md#section15977111914538)。
4. 待机屏保卡片只支持Phone中的部分机型。

## 开启方式

待机屏保功能在系统上默认是开启的，功能开关路径“设置>桌面和个性化>待机屏保设置”，开关界面如下图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/xy7xDTLuSKeiuyStc5wmtQ/zh-cn_image_0000002834465317.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=851A5C530B6D96B4717FED6AED0FABBBDB58660FFE650902606FAD39C0DB33A7 "单击放大")

## 使用步骤

待机屏保支持卡片展示与卡片编辑功能（添加、移除），具体操作步骤如下：

1. 进入待机屏保界面：插入充电器或开启“不充电可显示” 开关，设备横屏锁屏并与桌面夹角45°~90°稳定摆放（折叠机需切换为外屏；同时折叠机支持帐篷模式显示），即可进入待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/HxsOirmXSqe7dM8ILdvG8g/zh-cn_image_0000002806145568.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DF9D02A3AC869A98C192494638EE1B6D9CA86B879431CC4FED63504B416DA17 "单击放大")
2. 进入待机屏保编辑界面：在待机屏保界面长按或双指捏合即可进入编辑界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/L5bO3MuERSyKZvgnx6q0zg/zh-cn_image_0000002834385325.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C055A6C04254505AD125C53099B26DB6567D11ACF44A6066D791989FBC7C265 "单击放大")
3. 进入待机屏保卡片中心界面：在待机屏保编辑界面，上滑左侧或右侧列表至最后，点击“+”弹出卡片管理页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/Vl1J1-lfTsqCEAnGxWWCjA/zh-cn_image_0000002805985636.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=B80E792126724328F29F407C16A50A157DD72A74D090AFC67B45BF0A625E0A8A "单击放大")
4. 进入待机屏保卡片管理页面：在待机屏保卡片中心点击“建议”会显示推荐的卡片，或者点击应用列表中的应用，弹出对应的卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/eTNAYpqAQDukXEl9Kek5zg/zh-cn_image_0000002834465319.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=66114F9EC0E4560DEA7C3E83527D33347168CA0A000B391298E9C79D92CAF87B "单击放大")
5. 添加卡片：在待机屏保卡片管理页面，选择好卡片后，点击“添加”按钮即可添加到待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/ZhAFZ-TJSyqRoIeyVQt2lA/zh-cn_image_0000002806145570.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=07E003A35445972C60BB19FBDD460397E410F721973B651A4C193AE9E1A1C37D "单击放大")
6. 移除卡片：进入待机屏保编辑界面，点击卡片右上角的“-”即可移除卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/x3P1x1_KSmiUgTkk9VQZDg/zh-cn_image_0000002834385327.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=9070BCFC9B7CFDDBDA0C4B59E63C541215BA0A457F77CBBBDB230A6BD76411D6 "单击放大")

## 开发准备

### 待机屏保开放能力申请

待机屏保卡片会展示在设备的待机屏保界面，开发者需申请上架开放能力，用以保护数据隐私安全。

因此在应用调试或发布时，必须使用[手动签名](ide-signing-manual.md)，并在手动签名[申请Profile](../app/agc-help-debug-profile-0000002248181278.md)过程中[创建HarmonyOS应用](../app/agc-help-create-app-0000002247955506.md)，创建应用时参考如下指导为应用接入开放能力。

1. 登录AppGallery Connect，选择“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/yrOt3gaWRA-gXGNcLHXtmA/zh-cn_image_0000002834465313.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=B94DCB7127BEF6714CC320AC1CC6990C55A772E30E084123215A1263E499F894 "单击放大")
2. 在项目列表中找到您的项目，并点击选择需开启开放能力的应用/元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/dRO0MJSuQUm-FzMYoda_tg/zh-cn_image_0000002806145564.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E6E61D04AEB34E4F088E538D9650068A8C82CA224398A4AE3615DC65FD0D355 "单击放大")
3. 在“开放能力管理”页面，点击待机屏保卡片对应的申请按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/I00D9YxpTa21WDmjCprV5Q/zh-cn_image_0000002805985638.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=962A198204BA65989ABEB1457575594EDD5C6133C32F78A428B552E2F45A45D1 "单击放大")
4. 在“新建业务申请”窗口填写申请信息，然后点击“提交”。

   申请原因：必填，包括应用介绍、使用场景、申请用途，不超过512个字符。

   上传附件：选填，提供对应卡片UI设计释义材料，仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/xnWf-z0wT1636oMfY-F5sg/zh-cn_image_0000002834465321.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=C282BD9E764F188B0995894FE9375CD06BA30B3B6FB81FCE54811ED1B1B3E8B6 "单击放大")
5. 返回“开放能力管理”页面，原“申请”按钮变为置灰显示的“申请”，待机屏保卡片的能力开关已勾选。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/YWA400IYTryW_HhZduvVJg/zh-cn_image_0000002806145572.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=735447E0AD6249D66F7CDA66578DB597B282E0A01FECC54298A5EDD6575569BF "单击放大")

   至此，您的应用已成功开通待机屏保开放能力。

## 开发步骤

下面给出示例，实现待机屏保卡片展示。

1. [创建卡片](arkts-ui-widget-creation.md)。
2. 配置卡片在待机屏保界面展示。

   如果卡片不需要展示在待机屏保界面，配置isSupported字段为false;如果卡片已适配待机屏保卡片UX规范，配置isAdapted字段为true，系统会把卡片布局组件中backgroundImage移除；如果卡片涉及隐私敏感信息，需要配置isPrivacySensitive字段为true，用户将卡片添加到待机屏保界面则会有蒙版覆盖。具体参考[配置文件字段说明](arkts-ui-widget-configuration.md#配置文件字段说明)。

```ts
  // entry/src/main/resources/base/profile/form_config.json
  {
    "forms": [
      {
        "name": "widget",
        "displayName": "$string:widget_display_name",
        "description": "$string:widget_desc",
        "src": "./ets/widget/pages/WidgetCard.ets",
        "uiSyntax": "arkts",
        "isDynamic": true,
        "isDefault": true,
        "updateEnabled": false,
        "scheduledUpdateTime": "10:30",
        "renderingMode": "autoColor",
        "updateDuration": 1,
        "defaultDimension": "1*2",
        "supportDimensions": [
          "1*2",
          "2*2"
        ],
        "standby": {
          "isSupported": true,
          "isAdapted": true,
          "isPrivacySensitive": false
        }
      }
    ]
  }
```
