---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/calendar-service
title: 注册并管理一键服务日程
breadcrumb: 指南 > 应用服务 > Calendar Kit（日历服务） > 注册并管理一键服务日程
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:30+08:00
doc_updated_at: 2026-04-29
content_hash: sha256:e678618294f5471ad8805fafa4047330d88502509a550f0dd144af73c7244a07
---

## 场景介绍

Calendar Kit提供日程一键服务功能，比如一键入会、一键追剧、一键购物、一键查看等。注册日程一键服务后，用户可通过点击对应按钮拉起跳转链接，一步直达服务落地页，方便快捷。

## 服务器注册（配置一键服务跳转链接）

若需使用“日程一键服务”功能，需要按照以下步骤完成注册。

1. 进入[开发者管理中心](https://developer.huawei.com/consumer/cn/console/overview)，登录[企业账号](store-attribution-config-agc.md)（暂不支持个人开发者）。企业主账号无需手动添加权限；若使用团队成员账号，请确保使用企业主账号为其添加“小艺开放平台”的管理员权限，具体添加可见下图。

   选择团队账号，点击编辑，为对应的账号添加权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/PxUJGl3GS4WgKF1Y83wFUQ/zh-cn_image_0000002797992628.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=E298ADAA28F49120EB2FC130C24DEA95B318FA1C8A7205ED2DC25A6B4D6E7319)

   确认对应的信息后，点击下一步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/BMArZKwXTcy75X1zzgwEMQ/zh-cn_image_0000002826632495.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACA22A347DB45E134FB7CEB95BAFCBB5F2A0378647FCE7A01E9549CDBF6EF2B5)

   勾选小艺开放平台管理员，选择下一步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/k4x0IipUT9Wu4fiNvS-49Q/zh-cn_image_0000002826512555.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=A150365F39B5001FE05CADED47C6FFA12C986413377C3677EDC437712B92D80C)
2. 登录成功后，在侧边栏菜单中**生态服务**下选择**智慧服务**，点击进入**小艺开放平台**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/-iPoBYiqTdyuN8RghRBm6A/zh-cn_image_0000002798152560.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=25835D1ECB4F39308DC29CD19F2A16FEC323B7954D064FE8AA91C93784AB2A23)
3. 进入页面后，选择右侧**资源管理**，点击选择**其他服务**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/EcHxIw_JQIOiuZhDljN6TQ/zh-cn_image_0000002797992630.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3C1360A12D7CEDCFA34FAC2D613ED97075D69E7DCCD032BA4625C051EE76ECC)
4. 进入页面后，点击右侧**创建服务**按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/GaAHoDGIRVS0We9lLV8j6w/zh-cn_image_0000002826632497.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF1EEDF836C091692FC6979B9E97ED4D84F4B1ABE6710D8D6D0BF8F5EB00FA00)
5. 选择服务模型。

   选择**自定义模型**，填写**服务名称**、**服务分类**、**默认语言**，点击**创建**按钮。

   **服务名称**：可由用户自定义，推荐使用“应用名+日历一键服务”的组合命名形式。

   **服务分类**：开发者根据实际业务类型自行选择。

   **默认语言**：由开发者根据业务选择配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/DZc1iNhNRwO0fJSEcHGfWg/zh-cn_image_0000002826512557.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C3D200D16B1F68BBF8F0CFE637B45694E377F8997E07BF85EE491A008202B12)
6. 创建完成后，填写服务的**基本信息**，点击**保存**按钮。

   **服务分类**：选择实用工具/日历。

   **服务版本号**和**版本描述**可由开发者自定义，平台审核不关注此信息。

   **服务分级**：由开发者根据业务选择配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/oQHeJ3hWS1qqZRmknXsItw/zh-cn_image_0000002798152562.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=E94F1FC403E129AF3B9B621D7A1619DF6DCC492170E75B1B8A2016834DFBDDB3)
7. 填写**服务呈现信息**，点击**保存**按钮。

   此页面必填字段均由开发者根据业务选择配置。建议在服务预览处上传用户界面示意图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/TSafeyyuSmubFx8qX002OA/zh-cn_image_0000002797992632.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B4D42B7540E32031514117FD3D039DB9DD366DC21FAEED41735F3200D031FCF)
8. 进入**配置**，选择**新增用户意图**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/PS-CQ5LHTD2x0dg6NFFiGw/zh-cn_image_0000002826632499.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B9BE5962EA5CE1C95188A8E97BE66865BD23613AED1626733EDEFA97CCB9C6C)
9. 配置意图。

   1. 设置**意图标识**、**意图名称**和**意图分类**，勾选一键服务。意图分类选择“查日历”。
   2. 勾选一键服务之后，选择**服务类型**（请与Calendar Kit提供的日程服务类型[ServiceType](../harmonyos-references/js-apis-calendarmanager.md#servicetype)一致），点击**添加关联**按钮，输入**app包名**及**app名称**（请确保app包名及app名称准确匹配，否则一键服务无法生效）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/uOdJ0GvGRAmf7Sx4y4YJLw/zh-cn_image_0000002826512559.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6E584C5F46C4F3CE425301F48190E8BD9A5CF675DB7DA1B6A00D6AE25D3059A)
10. 配置意图的**实现类型**，选择**APK/RPK/FA/H5 link**，选择**新增实现**，点击**配置**按钮。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/F70-FuCLQGORN2WK7eqnSA/zh-cn_image_0000002798152564.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E5A8BFFBB5F6712AE8CB01D00DA9E47BD4F59BF1245BD61257CB66F2279BAB4)
11. 进入新增实现页面，填写**基本信息**和**配置方式**后，选择**保存**。

    1. 填写基本信息。实现名称由开发者根据业务自定义，推荐使用“应用名+一键服务类型”命名。
    2. 选择配置方式，勾选**HAP LINK**。

       填写准确的**App名称**（若下拉菜单中无匹配项，可直接输入）和**App包名**。

       填写**跳转链接**，即用户在系统日历中点击一键服务按钮拉起的落地页；请勿打开**跳转参数**开关。

       **说明** 

       跳转链接为链接模板，实际[EventService](../harmonyos-references/js-apis-calendarmanager.md#eventservice)填入的uri需遵循此模板。例如，若填写跳转链接为“demo://mobile/player?params=”，则对应可匹配的uri为“demo://mobile/player?params=AAAABBBBCCCCDDDD”，其中“=”及“=”之前的部分为强校验，“=”之后的部分可由业务方根据需要自定义。

       其他必填字段，由开发者根据业务自行配置。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/6W-Pp-ffRFu7pw-yw0dv3g/zh-cn_image_0000002797992634.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=618FFA4FDF991D737EF4EB83A6CE364D6FBD6E6FA976B50E3DC65253692FD421)

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/uY87jSUfRxiO0fgntQEZJA/zh-cn_image_0000002826632501.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=84012730FFFEEE2859186674C80220961663B4C5034187FCB23184E5814F2AE3)
12. 完成以上所有配置后，切换到**发布**模块，点击**上架**按钮，等待后台审核后，完成意图发布。

**说明** 

若已完成上架的服务，支持根据上文步骤再次调整修改，修改完成后，点击**升级**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/ekDvDgOiTUSsZ198nd9qEw/zh-cn_image_0000002826512561.png?HW-CC-KV=V1&HW-CC-Date=20261201T092030Z&HW-CC-Expire=31536000000&HW-CC-Sign=B80CB3F89939C853E88F02DEEDBAFE3706A444D0F4626D340FCDC4B7F4F46866)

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
