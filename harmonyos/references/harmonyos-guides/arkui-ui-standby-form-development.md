---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui-ui-standby-form-development
title: ArkTS待机屏保卡片
breadcrumb: 指南 > 应用框架 > Form Kit（卡片开发服务） > ArkTS卡片开发（推荐） > ArkTS卡片提供方开发指导 > ArkTS待机屏保卡片
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:33+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:7ae45d7e1fb343ccba86d0b703dc48eacb353bb5039e7ce64927805701d88f00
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/XjymoFx-RwWGbrXZHNZBfQ/zh-cn_image_0000002797991958.png?HW-CC-KV=V1&HW-CC-Date=20261201T091933Z&HW-CC-Expire=31536000000&HW-CC-Sign=257C0D116D33B0EDAC2DD70FBB929EDB2372E798CBEB360ED0AA59B5C10317F9 "点击放大")

## 使用步骤

待机屏保支持卡片展示与卡片编辑功能（添加、移除），具体操作步骤如下：

1. 进入待机屏保界面：插入充电器或开启“不充电可显示” 开关，设备横屏锁屏并与桌面夹角45°~90°稳定摆放（折叠机需切换为外屏；同时折叠机支持帐篷模式显示），即可进入待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/jrOUpliTRsG9Jc_uex8HmA/zh-cn_image_0000002826631827.png?HW-CC-KV=V1&HW-CC-Date=20261201T091933Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B6BD303F7998A8561D187962D86114BE8CE68BA381C07A3A74327CFC16F7FAF "点击放大")
2. 进入待机屏保编辑界面：在待机屏保界面长按或双指捏合即可进入编辑界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/z2PcUbtbRxmEWOt01YxeTA/zh-cn_image_0000002826511887.png?HW-CC-KV=V1&HW-CC-Date=20261201T091933Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1F4D1DDFA79ECA5BD254C5D13A9FE646175C67BA79A376C008A6D651326D55C "点击放大")
3. 进入待机屏保卡片中心界面：在待机屏保编辑界面，上滑左侧或右侧列表至最后，点击“+”弹出卡片管理页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/q-mW386qQHOBSfJ_JkwI0g/zh-cn_image_0000002798151888.png?HW-CC-KV=V1&HW-CC-Date=20261201T091933Z&HW-CC-Expire=31536000000&HW-CC-Sign=51A58876DBA91F6D31A5E79251402B018F29CE516F399E4F53BE5AD1E9F09D16 "点击放大")
4. 进入待机屏保卡片管理页面：在待机屏保卡片中心点击“建议”会显示推荐的卡片，或者点击应用列表中的应用，弹出对应的卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/EOHnhP7ySmGfA_bd4iKRPQ/zh-cn_image_0000002797991960.png?HW-CC-KV=V1&HW-CC-Date=20261201T091933Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EB19294106198CFC1C8B9A5B3BA7C7C77D9CF4F16E93B350DD53A45C5F351E7 "点击放大")
5. 添加卡片：在待机屏保卡片管理页面，选择好卡片后，点击“添加”按钮即可添加到待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/ylqDgfD-TGCRyh04i44Fnw/zh-cn_image_0000002826631829.png?HW-CC-KV=V1&HW-CC-Date=20261201T091933Z&HW-CC-Expire=31536000000&HW-CC-Sign=339CB3226B94A02177A16361372FA5901CFA3F8BB0A616EAF08CB423FE3F4E57 "点击放大")
6. 移除卡片：进入待机屏保编辑界面，点击卡片右上角的“-”即可移除卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/qGqPA04-RNuoufaZfui2-g/zh-cn_image_0000002826511889.png?HW-CC-KV=V1&HW-CC-Date=20261201T091933Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EF60798912F68DCB891DCBF7E33C14345DC63E921124382D59AEE1C2033D1EF "点击放大")

## 开发准备

### 待机屏保开放能力申请

待机屏保卡片会展示在设备的待机屏保界面，开发者需申请上架开放能力，用以保护数据隐私安全。

因此在应用调试或发布时，必须使用[手动签名](ide-signing-manual.md)，并在手动签名[申请Profile](../app/agc-help-debug-profile-0000002248181278.md)过程中[创建HarmonyOS应用](../app/agc-help-create-app-0000002247955506.md)，创建应用时参考如下指导为应用接入开放能力。

1. 登录AppGallery Connect，选择“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/djTuFhm0SpSU1jPjtpv3vQ/zh-cn_image_0000002797991954.png?HW-CC-KV=V1&HW-CC-Date=20261201T091933Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA0755203A7A2EA638E69149793D53F5BD108F4F6514E9D947E55AB70B3FA759 "点击放大")
2. 在项目列表中找到您的项目，并点击选择需开启开放能力的应用/元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/cvXpnC2qSCCk0IBZLWzcbg/zh-cn_image_0000002826631823.png?HW-CC-KV=V1&HW-CC-Date=20261201T091933Z&HW-CC-Expire=31536000000&HW-CC-Sign=D67D504688A929681FD8F065FF81EA7AE6C146D33CC6C889E89B21FBA556E62C "点击放大")
3. 在“开放能力管理”页面，点击待机屏保卡片对应的申请按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/oYavuHQlRoG8k3b-jN-K3w/zh-cn_image_0000002798151890.png?HW-CC-KV=V1&HW-CC-Date=20261201T091933Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAD9341C80CDEB25D7C5BF8218DA1B31579718C14C120A36D808B3E7760035D0 "点击放大")
4. 在“新建业务申请”窗口填写申请信息，然后点击“提交”。

   申请原因：必填，包括应用介绍、使用场景、申请用途，不超过512个字符。

   上传附件：选填，提供对应卡片UI设计释义材料，仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/D_Gixw7NT5Gc62onBLdbUA/zh-cn_image_0000002797991962.png?HW-CC-KV=V1&HW-CC-Date=20261201T091933Z&HW-CC-Expire=31536000000&HW-CC-Sign=084690452D992B43FDE9AAFA5434CDDD88F8C4D058DA3155AEE43C8A60A0F0BD "点击放大")
5. 返回“开放能力管理”页面，原“申请”按钮变为置灰显示的“申请”，待机屏保卡片的能力开关已勾选。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/WnPl_4EZTYu4EbM3VQ8CCw/zh-cn_image_0000002826631831.png?HW-CC-KV=V1&HW-CC-Date=20261201T091933Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D71F743E6B67DAE1B8C8AC0FDEFD192FDC3DFFCDD38F6318A2B943E9BFD1157 "点击放大")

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
