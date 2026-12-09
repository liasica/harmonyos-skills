---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/calendar-service
title: 注册并管理一键服务日程
breadcrumb: 指南 > 应用服务 > Calendar Kit（日历服务） > 注册并管理一键服务日程
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:37+08:00
doc_updated_at: 2026-04-29
content_hash: sha256:80fc683a45ca174c698a7ec1f35ff6243465ea0e37554b38be795d5a2009701a
---

## 场景介绍

Calendar Kit提供日程一键服务功能，比如一键入会、一键追剧、一键购物、一键查看等。注册日程一键服务后，用户可通过点击对应按钮拉起跳转链接，一步直达服务落地页，方便快捷。

## 服务器注册（配置一键服务跳转链接）

若需使用“日程一键服务”功能，需要按照以下步骤完成注册。

1. 进入[开发者管理中心](https://developer.huawei.com/consumer/cn/console/overview)，登录[企业账号](store-attribution-config-agc.md)（暂不支持个人开发者）。企业主账号无需手动添加权限；若使用团队成员账号，请确保使用企业主账号为其添加“小艺开放平台”的管理员权限，具体添加可见下图。

   选择团队账号，点击编辑，为对应的账号添加权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/jiEPHq2lS7yl7msg-Wrx2g/zh-cn_image_0000002801148046.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=66101FED578592073A37903A0A836A9EBAAF74FA4F186012938BF3A2FACCC935)

   确认对应的信息后，点击下一步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/Kvp8DaZCQtGeOm9xO4IIsQ/zh-cn_image_0000002829707901.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BEB9BAEE8C02B9DEA4A3072EF59D4A3E6E7BD0FE5467E07CB3629B0CF644DEA)

   勾选小艺开放平台管理员，选择下一步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/cMc9JPxYQA-UvuBozONomg/zh-cn_image_0000002829747843.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F95AB4D2E4A024C7E95EE4E9F4F04E953CAF262BFA2FB06450208B4E7859686)
2. 登录成功后，在侧边栏菜单中**生态服务**下选择**智慧服务**，点击进入**小艺开放平台**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/oIE0ZP-wS9STQYmQbaNuyQ/zh-cn_image_0000002801307990.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ED2297E5A75834DF121F45A527D1D51D79381BD971F42BE66F2A8E30B7BD072)
3. 进入页面后，选择右侧**资源管理**，点击选择**其他服务**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/KzFiqVcWS9akxP8-5Qztmg/zh-cn_image_0000002801148048.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ED57EFA8C6DA34626376F7C9A8CF15896B51FDF44DB0C53506D8176FB0458EA)
4. 进入页面后，点击右侧**创建服务**按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/BRJVlShPR72sWn56stSDVQ/zh-cn_image_0000002829707903.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=25890E9A31A36B44A0F250809FFC54C20D7AC83BBEAF3D3E316FE368E2818CEE)
5. 选择服务模型。

   选择**自定义模型**，填写**服务名称**、**服务分类**、**默认语言**，点击**创建**按钮。

   **服务名称**：可由用户自定义，推荐使用“应用名+日历一键服务”的组合命名形式。

   **服务分类**：开发者根据实际业务类型自行选择。

   **默认语言**：由开发者根据业务选择配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/CouyUPlwRRCaC9m-SgtaEg/zh-cn_image_0000002829747845.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=7846DADA46FB4B3312788CE217AE2F3F70F2AC38BC8E074124D9B3E3CCAC0E9F)
6. 创建完成后，填写服务的**基本信息**，点击**保存**按钮。

   **服务分类**：选择实用工具/日历。

   **服务版本号**和**版本描述**可由开发者自定义，平台审核不关注此信息。

   **服务分级**：由开发者根据业务选择配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/0uLLfxm-QGWeHZJnNYZe1A/zh-cn_image_0000002801307992.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=04BA4F996BF7D4D0190F8478ED4F30D02F981F6FC6A67C764947C75BC993DD96)
7. 填写**服务呈现信息**，点击**保存**按钮。

   此页面必填字段均由开发者根据业务选择配置。建议在服务预览处上传用户界面示意图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/gfkanzQKQzyPTszzQXf8Ng/zh-cn_image_0000002801148050.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=611B886C30212DEB92032620E39B73E399F410CD67E32EE7BC28461B62972E49)
8. 进入**配置**，选择**新增用户意图**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/Rm_MmEWzSf6HzfcCD3DxHw/zh-cn_image_0000002829707905.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D56D4336DF223C9619FA9707032DB8C6C229F1D42E967C9D47AF9E5B1238FC47)
9. 配置意图。

   1. 设置**意图标识**、**意图名称**和**意图分类**，勾选一键服务。意图分类选择“查日历”。
   2. 勾选一键服务之后，选择**服务类型**（请与Calendar Kit提供的日程服务类型[ServiceType](../harmonyos-references/js-apis-calendarmanager.md#servicetype)一致），点击**添加关联**按钮，输入**app包名**及**app名称**（请确保app包名及app名称准确匹配，否则一键服务无法生效）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/LHvwdPcFSOi2hQSa57PbJw/zh-cn_image_0000002829747847.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CF36A5B65C3E37BE25AF18DA2654A8DA7E95A85449968B637781272AA479BFC)
10. 配置意图的**实现类型**，选择**APK/RPK/FA/H5 link**，选择**新增实现**，点击**配置**按钮。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/CdsNu4qRTHqyHQmrXPT9Eg/zh-cn_image_0000002801307994.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBB7241709F3CFBD7C0411830FCF53D0659812C9F8D2D1303080B59BBEA96AEC)
11. 进入新增实现页面，填写**基本信息**和**配置方式**后，选择**保存**。

    1. 填写基本信息。实现名称由开发者根据业务自定义，推荐使用“应用名+一键服务类型”命名。
    2. 选择配置方式，勾选**HAP LINK**。

       填写准确的**App名称**（若下拉菜单中无匹配项，可直接输入）和**App包名**。

       填写**跳转链接**，即用户在系统日历中点击一键服务按钮拉起的落地页；请勿打开**跳转参数**开关。

       **说明** 

       跳转链接为链接模板，实际[EventService](../harmonyos-references/js-apis-calendarmanager.md#eventservice)填入的uri需遵循此模板。例如，若填写跳转链接为“demo://mobile/player?params=”，则对应可匹配的uri为“demo://mobile/player?params=AAAABBBBCCCCDDDD”，其中“=”及“=”之前的部分为强校验，“=”之后的部分可由业务方根据需要自定义。

       其他必填字段，由开发者根据业务自行配置。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/lKwkE0XzTFyZln4IJ9c4kg/zh-cn_image_0000002801148052.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD20118FDDA336FACFB37F924690F8CAE0709B42DF84423B21CA401E68072ECA)

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/VL9iuuDETMCyu5unvWjqlg/zh-cn_image_0000002829707907.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=05C7DC844BB4F4173A51042D7E5E1E92A3472505572866AF4D5A6C3574763C77)
12. 完成以上所有配置后，切换到**发布**模块，点击**上架**按钮，等待后台审核后，完成意图发布。

**说明** 

若已完成上架的服务，支持根据上文步骤再次调整修改，修改完成后，点击**升级**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/fT4oxKf-SAqq5SXYwahXwg/zh-cn_image_0000002829747849.png?HW-CC-KV=V1&HW-CC-Date=20261209T043836Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A55F1E4A0EB90DBCE619885128C823194422B72963D440687237756C60BA06E)

## 客户端添加一键服务日程

一键服务注册成功后，即完成系统日历跳转链接配置（支持在系统日历界面显示对应功能按钮）；若想实现一键服务体验，还需在客户端进行相关配置。

配置步骤如下：

1. 在module.json5文件中，配置相关字段。

   需配置"exported"字段为true。

   并配置["skills"](module-configuration-file.md#skills标签)中的"actions"字段，"actions"标识能够接收的Action值集合，取值通常为系统预定义的action值，也允许自定义。actions不能为空，actions为空会造成目标方匹配失败，常见的action取值可见[action常数说明](../harmonyos-references/js-apis-ability-wantconstant.md#action)。

   最后配置"uris"字段，"uris"需与注册时的链接模板相匹配。

   比如，服务器端注册时填写的uri模板链接若为"demo://mobile/player?params="，则“=”前的内容为强校验，“=”后的内容为**业务需要使用的参数列表**，可在使用日历服务写入日程时根据各业务实际情况进行指定。参数列表中不得直接包含字符“=”或“&”，请注意使用decodeURI()/encodeURI()进行转换。

   ```json5
   {
     "module": {
       "name": "xxx",
       "type": "xxx",
       // ...
       "abilities": [
         {
           "name": "xxxxxxx",
           // ...
           "exported": true,
           "skills": [
             {
               // ...
              "actions": [
                "ohos.want.action.viewData"
               ],
               "uris": [
                 {
                   "scheme":"demo",
                   "host":"mobile",
                   "pathStartWith": "player"
                 }
               ],
             }
           ]
         }
       ],
     }
   }
   ```
2. 在被拉起的落地页EntryAbility中的onCreate、onNewWant接口中的[want对象](../harmonyos-references/js-apis-app-ability-want.md)内存在对应的拉起信息，开发者可通过对应参数实现对应跳转逻辑，本文不再赘述。
3. 调用[addEvent](../harmonyos-references/js-apis-calendarmanager.md#addevent)接口添加日程数据，后续即可见日历内出现含一键服务按钮的日程，点击即可跳转至对应落地页。

## 约束限制

* 普通日程（EventType.NORMAL）可以提供一键服务按钮的露出；重要日程（EventType.IMPORTANT）因数据结构和产品规格限制，即使配置正确也无法提供一键服务。
* 该服务仅在用户设备联网下载对应协议后，开发者写入的日程才会显示对应按钮。
* 一键服务按钮的展示规则为：日程详情内始终展示，月视图、桌面卡片在日程开始前15分钟展示。
* 在服务器端注册的服务协议完成上架，审核通过后，设备恢复出厂设置，或待当天零点后，功能可正式生效。
* 请确保服务器端填写的链接模版（[服务器注册（配置一键服务跳转链接）](calendar-service.md#服务器注册配置一键服务跳转链接)）、设备端三方应用侧写入的Event.Service.uri、module.json5配置的"uris"字段信息（[客户端添加一键服务日程](calendar-service.md#客户端添加一键服务日程)）相互匹配。
