---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui-ui-standby-form-development
title: ArkTS待机屏保卡片
breadcrumb: 指南 > 应用框架 > Form Kit（卡片开发服务） > ArkTS卡片开发（推荐） > ArkTS卡片提供方开发指导 > ArkTS待机屏保卡片
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:45+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:102c22ac6f00c2666abb67b3f30fefa3a3c70f2b304b42b74a45b6966fcfce6c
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
3. 待机屏保卡片有明确的UX设计规范。具体请参考设计指南中的[待机屏保](../design-guides/system-features-service-widget-0000002087671904.md#section966618274556)。
4. 待机屏保卡片只支持Phone中的部分机型。

## 开启方式

待机屏保功能在系统上默认是开启的，功能开关路径“设置>桌面和个性化>待机屏保设置”，开关界面如下图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/wLzn3a9VQpmuDc8sPHUKKw/zh-cn_image_0000002801147354.png?HW-CC-KV=V1&HW-CC-Date=20261209T043745Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDF21726DE19D987248E2DAB025A16B986D5086334590C2CA6DC4F81A7D66070 "单击放大")

## 使用步骤

待机屏保支持卡片展示与卡片编辑功能（添加、移除），具体操作步骤如下：

1. 进入待机屏保界面：插入充电器或开启“不充电可显示” 开关，设备横屏锁屏并与桌面夹角45°~90°稳定摆放（折叠机需切换为外屏；同时折叠机支持帐篷模式显示），即可进入待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/9B-2l9MwRKWhg3_ryZoO_Q/zh-cn_image_0000002829707213.png?HW-CC-KV=V1&HW-CC-Date=20261209T043745Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DE38E299A29C3E9180DEFC836AF5ACD05C7ADA221227E8E5A30C3E4D86D1786 "单击放大")
2. 进入待机屏保编辑界面：在待机屏保界面长按或双指捏合即可进入编辑界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/cEv4atSGT6mpWuONQt6Nqg/zh-cn_image_0000002829747153.png?HW-CC-KV=V1&HW-CC-Date=20261209T043745Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6B55FA462DF1AE73190E133F85E84FBC65F5DA90784EAEE9AA9118F08E54AAF "单击放大")
3. 进入待机屏保卡片中心界面：在待机屏保编辑界面，上滑左侧或右侧列表至最后，点击“+”弹出卡片管理页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/RcO3wvaeTqKIurF1k2ZoKw/zh-cn_image_0000002801307302.png?HW-CC-KV=V1&HW-CC-Date=20261209T043745Z&HW-CC-Expire=31536000000&HW-CC-Sign=54B3DF7926C8BB3325AC680A516E7FB07BFB60D01A2C57E2CCEDC2B2B0441CC7 "单击放大")
4. 进入待机屏保卡片管理页面：在待机屏保卡片中心点击“建议”会显示推荐的卡片，或者点击应用列表中的应用，弹出对应的卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/_8OJZ_F3Qb6FGLlB6mlFUg/zh-cn_image_0000002801147356.png?HW-CC-KV=V1&HW-CC-Date=20261209T043745Z&HW-CC-Expire=31536000000&HW-CC-Sign=23A7846C8B938F01B8FBF88D16828267A0FB58DA41080CA9D4CF77BB8911A124 "单击放大")
5. 添加卡片：在待机屏保卡片管理页面，选择好卡片后，点击“添加”按钮即可添加到待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/9Rr1_UETSL-6gec1atQlCQ/zh-cn_image_0000002829707215.png?HW-CC-KV=V1&HW-CC-Date=20261209T043745Z&HW-CC-Expire=31536000000&HW-CC-Sign=8847D86653E927E055A2B979A94F43C74FE5CEE837C170557CA40507D55AEA27 "单击放大")
6. 移除卡片：进入待机屏保编辑界面，点击卡片右上角的“-”即可移除卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/UZxj4c6GRGi4aJtVKtWD9Q/zh-cn_image_0000002829747155.png?HW-CC-KV=V1&HW-CC-Date=20261209T043745Z&HW-CC-Expire=31536000000&HW-CC-Sign=B321F08F532DC4F0BED9026467EEF3611C532C8DBA5791A772033CB05D205ED1 "单击放大")

## 开发准备

### 待机屏保开放能力申请

待机屏保卡片会展示在设备的待机屏保界面，开发者需申请上架开放能力，用以保护数据隐私安全。

因此在应用调试或发布时，必须使用[手动签名](ide-signing-manual.md)，并在手动签名[申请Profile](../app/agc-help-debug-profile-0000002248181278.md)过程中[创建HarmonyOS应用](../app/agc-help-create-app-0000002247955506.md)，创建应用时参考如下指导为应用接入开放能力。

1. 登录AppGallery Connect，选择“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/d7mau1hRQZCcoZyXjLIBsQ/zh-cn_image_0000002801147350.png?HW-CC-KV=V1&HW-CC-Date=20261209T043745Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD20880277CFBB05EDF0594502549872962F5428B8D051238D4220604B465059 "单击放大")
2. 在项目列表中找到您的项目，并点击选择需开启开放能力的应用/元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/iMt7hxyvSp-7L26408fGiQ/zh-cn_image_0000002829707209.png?HW-CC-KV=V1&HW-CC-Date=20261209T043745Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C24B8A9638E4DFA97EE35ECC3554428CB1D9882289AFDF08FEB7F0FA870C159 "单击放大")
3. 在“开放能力管理”页面，点击待机屏保卡片对应的申请按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/WFTjPKc2QJ6T2clDGzs5Jw/zh-cn_image_0000002801307304.png?HW-CC-KV=V1&HW-CC-Date=20261209T043745Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1381F03E5DAB12223332B3250665886B6349271B6E35AEE7D11613F2BD3033A "单击放大")
4. 在“新建业务申请”窗口填写申请信息，然后点击“提交”。

   申请原因：必填，包括应用介绍、使用场景、申请用途，不超过512个字符。

   上传附件：选填，提供对应卡片UI设计释义材料，仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/mMS_y6gGQCOwWf4-dXkSHQ/zh-cn_image_0000002801147358.png?HW-CC-KV=V1&HW-CC-Date=20261209T043745Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF5583DE583973FEDB9563192CAE35055A0375BBB57767251BE96E0FAF981813 "单击放大")
5. 返回“开放能力管理”页面，原“申请”按钮变为置灰显示的“申请”，待机屏保卡片的能力开关已勾选。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/Ru10PVRwTFyo60_rTEHnJw/zh-cn_image_0000002829707217.png?HW-CC-KV=V1&HW-CC-Date=20261209T043745Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8C733D5EBB5C791011AFD5157E2FB498A79B320357936A48ABD92E78FDB8D66 "单击放大")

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
