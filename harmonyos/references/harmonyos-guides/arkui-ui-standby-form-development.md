---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkui-ui-standby-form-development
title: ArkTS待机屏保卡片
breadcrumb: 指南 > 应用框架 > Form Kit（卡片开发服务） > ArkTS卡片开发（推荐） > ArkTS卡片提供方开发指导 > ArkTS待机屏保卡片
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:36+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:3e7a929dd6ed0a173d5ca04e56572222c98b0c2593e858ccdc122f20cdbe3f83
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/yBSi_87LR9S5mn_HQFVlVA/zh-cn_image_0000002812745256.png?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=57BF524A20E6708EC20E8A3B8D6576DC082C3624E41B21000F86B82AF0A0E4BC "单击放大")

## 使用步骤

待机屏保支持卡片展示与卡片编辑功能（添加、移除），具体操作步骤如下：

1. 进入待机屏保界面：插入充电器或开启“不充电可显示” 开关，设备横屏锁屏并与桌面夹角45°~90°稳定摆放（折叠机需切换为外屏；同时折叠机支持帐篷模式显示），即可进入待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/Ru-V-pvNTsKGX4jTm0Z1hg/zh-cn_image_0000002840745101.png?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D3975E7633500116CEE5B5AB49FD2D77557285A0C68706C060E08D0902A5EC8 "单击放大")
2. 进入待机屏保编辑界面：在待机屏保界面长按或双指捏合即可进入编辑界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/Fi0sol4ETQaYjeNABfekLA/zh-cn_image_0000002840625111.png?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=6499F3D575E4B3B3F204C5767384B3441B36555E6D889FF334BD52C599010B76 "单击放大")
3. 进入待机屏保卡片中心界面：在待机屏保编辑界面，上滑左侧或右侧列表至最后，点击“+”弹出卡片管理页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/rMmjT4jlRwCGvjT0wlAJJQ/zh-cn_image_0000002812585256.png?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF13DBA1F2345B230C29EDCF8B64E2C3DBF18BABE97BE43D0FA922BA2DB74403 "单击放大")
4. 进入待机屏保卡片管理页面：在待机屏保卡片中心点击“建议”会显示推荐的卡片，或者点击应用列表中的应用，弹出对应的卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/6gsB_3Z1RvSZiMN0mK56Yw/zh-cn_image_0000002812745258.png?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=146A6FE82C1C924627C26AD64B7FCDB636DF8D857A1F24C5F91F0803FBB7737D "单击放大")
5. 添加卡片：在待机屏保卡片管理页面，选择好卡片后，点击“添加”按钮即可添加到待机屏保界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/0-onLZsHSW6mtXQqb2DY3g/zh-cn_image_0000002840745103.png?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A63D2897F64C9DB380B8356A989658D5FA2628CB312B0EF1DCD75950E094B26 "单击放大")
6. 移除卡片：进入待机屏保编辑界面，点击卡片右上角的“-”即可移除卡片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/cpoJ_pF5RTus7kSmLeAhBw/zh-cn_image_0000002840625113.png?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=74DC60D9B483D8059EA8E6ADF80B825F336D2FC16A0BC0F4D0788FE6B53725C1 "单击放大")

## 开发准备

### 待机屏保开放能力申请

待机屏保卡片会展示在设备的待机屏保界面，开发者需申请上架开放能力，用以保护数据隐私安全。

因此在应用调试或发布时，必须使用[手动签名](ide-signing-manual.md)，并在手动签名[申请Profile](../app/agc-help-debug-profile-0000002248181278.md)过程中[创建HarmonyOS应用](../app/agc-help-create-app-0000002247955506.md)，创建应用时参考如下指导为应用接入开放能力。

1. 登录AppGallery Connect，选择“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/pG_yhylNToq4-J3z5kWlRw/zh-cn_image_0000002812745252.png?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1DB29DD274ECC0817B76F3431B3F11D2086659097799B517BA30614EED04078 "单击放大")
2. 在项目列表中找到您的项目，并点击选择需开启开放能力的应用/元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/XM2UJrH4QUGVnFtDvy31lQ/zh-cn_image_0000002840745097.png?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCB87D903F33568A0436E70B3C04236E26F919ED4C7FBC602280F3F01BFA92BD "单击放大")
3. 在“开放能力管理”页面，点击待机屏保卡片对应的申请按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/ZrOm24kdTH6Cnd5vM2agPw/zh-cn_image_0000002812585258.png?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB209602DA9379F1AFB940997496CF187FF60DB052E85BCE2AB0BE08665A8747 "单击放大")
4. 在“新建业务申请”窗口填写申请信息，然后点击“提交”。

   申请原因：必填，包括应用介绍、使用场景、申请用途，不超过512个字符。

   上传附件：选填，提供对应卡片UI设计释义材料，仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/fWuQ0zzBTai_4ZPJAmi-WQ/zh-cn_image_0000002812745260.png?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=48A1A1A17A2FDC6292EFF7F0C146F3A437B4E599D83DA3ACA2C10BDF16BA0614 "单击放大")
5. 返回“开放能力管理”页面，原“申请”按钮变为置灰显示的“申请”，待机屏保卡片的能力开关已勾选。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/0aKWCbivQFOYNhUMhYEqIA/zh-cn_image_0000002840745105.png?HW-CC-KV=V1&HW-CC-Date=20261224T235935Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1376218D42F58206E42515BAF6D866ADEE288EAC8B80BC18192E0A6B73BBFC4 "单击放大")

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
