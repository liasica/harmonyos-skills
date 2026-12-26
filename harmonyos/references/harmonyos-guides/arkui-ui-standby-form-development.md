---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui-ui-standby-form-development
title: ArkTS待机屏保卡片
breadcrumb: 指南 > 应用框架 > Form Kit（卡片开发服务） > ArkTS卡片开发（推荐） > ArkTS卡片提供方开发指导 > ArkTS待机屏保卡片
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:01+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:9d330718bf6eec988d2055ebd39b9a6d946a68029fd828ca9328e4fe324b64b3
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/BEqRd8QMSTWFAFGGq1qYDA/zh-cn_image_0000002815738208.png?HW-CC-KV=V1&HW-CC-Date=20261226T232800Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AA08A29D68A49566B54D4207923AB88045922502AF5C428530942E021E85CCF "单击放大")

## 使用步骤

待机屏保支持卡片展示与卡片编辑功能（添加、移除），具体操作步骤如下：

1. 进入待机屏保界面：插入充电器或开启“不充电可显示” 开关，设备横屏锁屏并与桌面夹角45°~90°稳定摆放（折叠机需切换为外屏；同时折叠机支持帐篷模式显示），即可进入待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/FIArUsO4TZKwhby-k8HW9A/zh-cn_image_0000002815578238.png?HW-CC-KV=V1&HW-CC-Date=20261226T232800Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB6658774E4F55155575BED6CB98156E399686648A8F09BB2EAB4C884F8941CA "单击放大")
2. 进入待机屏保编辑界面：在待机屏保界面长按或双指捏合即可进入编辑界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/iMMN1ZUMQB6gscOQi9HlPQ/zh-cn_image_0000002843857981.png?HW-CC-KV=V1&HW-CC-Date=20261226T232800Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D4CD1648D7EA5C2015D734FEF7BDCE18C65D4F9995550BF56075D1A7021983B "单击放大")
3. 进入待机屏保卡片中心界面：在待机屏保编辑界面，上滑左侧或右侧列表至最后，点击“+”弹出卡片管理页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/zbWq2ELpTwytYc5yukAGgg/zh-cn_image_0000002843777999.png?HW-CC-KV=V1&HW-CC-Date=20261226T232800Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2F4AFD32462E4CED6F579E8384348F6B3812C1AA5E4FE5422DEA286B265E173 "单击放大")
4. 进入待机屏保卡片管理页面：在待机屏保卡片中心点击“建议”会显示推荐的卡片，或者点击应用列表中的应用，弹出对应的卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/i_n2gsyOQFigBd1qXpR20g/zh-cn_image_0000002815738210.png?HW-CC-KV=V1&HW-CC-Date=20261226T232800Z&HW-CC-Expire=31536000000&HW-CC-Sign=52139ECFDB8F214A5082BB022BDF8A1F8EE6BD31098B1951528A3429814086AD "单击放大")
5. 添加卡片：在待机屏保卡片管理页面，选择好卡片后，点击“添加”按钮即可添加到待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/pqztD8McSpyUcSkB_9sfBA/zh-cn_image_0000002815578240.png?HW-CC-KV=V1&HW-CC-Date=20261226T232800Z&HW-CC-Expire=31536000000&HW-CC-Sign=040D65E6185A691BCB510BA9F3D7A6160CE880F6571B6F81084236B00621F2C2 "单击放大")
6. 移除卡片：进入待机屏保编辑界面，点击卡片右上角的“-”即可移除卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/eMcKf4yoSHaYWghdXZuUIA/zh-cn_image_0000002843857983.png?HW-CC-KV=V1&HW-CC-Date=20261226T232800Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DECA52EDCA8DC32A1B208264255E9BC56CC88C8D0DFD59A84455E57806D0F8C "单击放大")

## 开发准备

### 待机屏保开放能力申请

待机屏保卡片会展示在设备的待机屏保界面，开发者需申请上架开放能力，用以保护数据隐私安全。

因此在应用调试或发布时，必须使用[手动签名](ide-signing-manual.md)，并在手动签名[申请Profile](../app/agc-help-debug-profile-0000002248181278.md)过程中[创建HarmonyOS应用](../app/agc-help-create-app-0000002247955506.md)，创建应用时参考如下指导为应用接入开放能力。

1. 登录AppGallery Connect，选择“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/q4GHleGZR9GRc5BIjN22nw/zh-cn_image_0000002815738204.png?HW-CC-KV=V1&HW-CC-Date=20261226T232800Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F0C96386A3C8D28EB2C0133BAB44BAFBBF18F0B611C15B9AA1F9F143405FD29 "单击放大")
2. 在项目列表中找到您的项目，并点击选择需开启开放能力的应用/元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/5PE-cfRzQlqw_RYwXQz3TQ/zh-cn_image_0000002815578234.png?HW-CC-KV=V1&HW-CC-Date=20261226T232800Z&HW-CC-Expire=31536000000&HW-CC-Sign=366FCBF86A906CB6BF23DA64B1F64E89428501C0220CBA2C3D3C3781581C256D "单击放大")
3. 在“开放能力管理”页面，点击待机屏保卡片对应的申请按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/Sc2ZAVi5Ri6cgvtNCDVQCA/zh-cn_image_0000002843778001.png?HW-CC-KV=V1&HW-CC-Date=20261226T232800Z&HW-CC-Expire=31536000000&HW-CC-Sign=04B0BC7F9A5C0688DC0CFD1104F03A5F8B56B4CB2144CEBFC207F9C6EA362357 "单击放大")
4. 在“新建业务申请”窗口填写申请信息，然后点击“提交”。

   申请原因：必填，包括应用介绍、使用场景、申请用途，不超过512个字符。

   上传附件：选填，提供对应卡片UI设计释义材料，仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/4vsjF00ySZG3AJVYHnAL6A/zh-cn_image_0000002815738212.png?HW-CC-KV=V1&HW-CC-Date=20261226T232800Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DCC22B771A653EB4725289D0AC033A87D9F9E464173B3E6F19BE84071D9C548 "单击放大")
5. 返回“开放能力管理”页面，原“申请”按钮变为置灰显示的“申请”，待机屏保卡片的能力开关已勾选。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/UVkpFEPARim9jw_pHBeycg/zh-cn_image_0000002815578242.png?HW-CC-KV=V1&HW-CC-Date=20261226T232800Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC7E3288DFD15D065116812AAC7C3D85AD02ECD80FA506AD08AD32885F3D818D "单击放大")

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
