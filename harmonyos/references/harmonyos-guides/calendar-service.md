---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/calendar-service
title: 注册并管理一键服务日程
breadcrumb: 指南 > 应用服务 > Calendar Kit（日历服务） > 注册并管理一键服务日程
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:31+08:00
doc_updated_at: 2026-04-29
content_hash: sha256:9d228777317d9f092c008defef7742d56715a9ade7a69857ce9172c1a4777351
---

## 场景介绍

Calendar Kit提供日程一键服务功能，比如一键入会、一键追剧、一键购物、一键查看等。注册日程一键服务后，用户可通过点击对应按钮拉起跳转链接，一步直达服务落地页，方便快捷。

## 服务器注册（配置一键服务跳转链接）

若需使用“日程一键服务”功能，需要按照以下步骤完成注册。

1. 进入[开发者管理中心](https://developer.huawei.com/consumer/cn/console/overview)，登录[企业账号](store-attribution-config-agc.md)（暂不支持个人开发者）。企业主账号无需手动添加权限；若使用团队成员账号，请确保使用企业主账号为其添加“小艺开放平台”的管理员权限，具体添加可见下图。

   选择团队账号，点击编辑，为对应的账号添加权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/vbKIvFwBRo6RmcUH39XXQg/zh-cn_image_0000002838484715.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=31CFDA1B0A12D309E59A3F3418419421690A1A1ED2DD197DAB333E3CAF5EA8E4)

   确认对应的信息后，点击下一步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/ywNdDh17Slm0Q1SuUzueqQ/zh-cn_image_0000002810364788.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=73C0CD23333D987086EC36894B1B71AD71B71043F7B49C67C191B048F85D6432)

   勾选小艺开放平台管理员，选择下一步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/zAV2aMhMRKG03foDOOrk0w/zh-cn_image_0000002838524685.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE5492F36C1AB068C825663C94152B5C54B8607DD0D8394AB8EEB2846C844BFD)
2. 登录成功后，在侧边栏菜单中**生态服务**下选择**智慧服务**，点击进入**小艺开放平台**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/6VQOk4mtQ0eGafGCbxyE7A/zh-cn_image_0000002810524784.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=A218C3BBA36070F048FFA2FD3B360A815B270D336E9A0C424AEFDD74E2A8F9FB)
3. 进入页面后，选择右侧**资源管理**，点击选择**其他服务**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/BHIH6Iy8Q0aGohRlW7N54g/zh-cn_image_0000002838484717.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=85A8F97C00432BE9A6545B917CB2E9D9D562F18EAFBC7B51FE5FF56E491DF1B5)
4. 进入页面后，点击右侧**创建服务**按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/48gu-1mpQ-OqMN5F6D7pAg/zh-cn_image_0000002810364790.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B17AB6F7FA27DAEEC7FCF2B3BAAF2A32527D5F7ACDB72FC30B142F3A6E6DCFB)
5. 选择服务模型。

   选择**自定义模型**，填写**服务名称**、**服务分类**、**默认语言**，点击**创建**按钮。

   **服务名称**：可由用户自定义，推荐使用“应用名+日历一键服务”的组合命名形式。

   **服务分类**：开发者根据实际业务类型自行选择。

   **默认语言**：由开发者根据业务选择配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/Jt-QLxQaQcGkgSzybcN79Q/zh-cn_image_0000002838524687.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5A1C0539C0F672846E80E4B0A98E8B4641BAB47F6F95C328E576425142FD348)
6. 创建完成后，填写服务的**基本信息**，点击**保存**按钮。

   **服务分类**：选择实用工具/日历。

   **服务版本号**和**版本描述**可由开发者自定义，平台审核不关注此信息。

   **服务分级**：由开发者根据业务选择配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/o_iswF0ITdOLbEI86IaG8w/zh-cn_image_0000002810524786.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=407251D5BF925B143B13C4684FD4A1DCE1643214EF5638A0450DB89665E406CF)
7. 填写**服务呈现信息**，点击**保存**按钮。

   此页面必填字段均由开发者根据业务选择配置。建议在服务预览处上传用户界面示意图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/rGZB1po8TyO-N9VgC2OUyw/zh-cn_image_0000002838484719.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C88360BAA8C03CE7A981F83B96CC5B5A66C04844DE443CFFC611A94184E3B15)
8. 进入**配置**，选择**新增用户意图**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/sFrhgskMS_W5OopWtaqyzA/zh-cn_image_0000002810364792.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4FF7CA19DF568D01555F7594BB7C38736B5D2948DE83CAB73DAA429FB7380A8)
9. 配置意图。

   1. 设置**意图标识**、**意图名称**和**意图分类**，勾选一键服务。意图分类选择“查日历”。
   2. 勾选一键服务之后，选择**服务类型**（请与Calendar Kit提供的日程服务类型[ServiceType](../harmonyos-references/js-apis-calendarmanager.md#servicetype)一致），点击**添加关联**按钮，输入**app包名**及**app名称**（请确保app包名及app名称准确匹配，否则一键服务无法生效）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/KvQN32cfTCWeYUR5qluqlA/zh-cn_image_0000002838524689.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=25BB3A911FA3967F1A5080CE42D7001C67850C8B10608976A8110FA037A65DC0)
10. 配置意图的**实现类型**，选择**APK/RPK/FA/H5 link**，选择**新增实现**，点击**配置**按钮。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/6shJyev_Q2y93Sy-STaRnQ/zh-cn_image_0000002810524788.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=1336086785BD9B52ACB0E4B5885C4531ED45FFADB7DA507E7E717A92B55D90EB)
11. 进入新增实现页面，填写**基本信息**和**配置方式**后，选择**保存**。

    1. 填写基本信息。实现名称由开发者根据业务自定义，推荐使用“应用名+一键服务类型”命名。
    2. 选择配置方式，勾选**HAP LINK**。

       填写准确的**App名称**（若下拉菜单中无匹配项，可直接输入）和**App包名**。

       填写**跳转链接**，即用户在系统日历中点击一键服务按钮拉起的落地页；请勿打开**跳转参数**开关。

       **说明** 

       跳转链接为链接模板，实际[EventService](../harmonyos-references/js-apis-calendarmanager.md#eventservice)填入的uri需遵循此模板。例如，若填写跳转链接为“demo://mobile/player?params=”，则对应可匹配的uri为“demo://mobile/player?params=AAAABBBBCCCCDDDD”，其中“=”及“=”之前的部分为强校验，“=”之后的部分可由业务方根据需要自定义。

       其他必填字段，由开发者根据业务自行配置。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/nEVO_NMOTD6c_TPJg-dGgQ/zh-cn_image_0000002838484721.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2C80BFFA091BDE58AE69B1CB244CC77705E637F48F1D1E055C5AE63B8DC45C9)

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/8UZZ1OTcSziBpNRa7i9DLw/zh-cn_image_0000002810364794.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7AB5C8B44D2442C7B4D41AE9699DC666DCB26483BB76BCF13D3E626D0999A98)
12. 完成以上所有配置后，切换到**发布**模块，点击**上架**按钮，等待后台审核后，完成意图发布。

**说明** 

若已完成上架的服务，支持根据上文步骤再次调整修改，修改完成后，点击**升级**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/_VMLMVmETe-jLc_lFTAq5A/zh-cn_image_0000002838524691.png?HW-CC-KV=V1&HW-CC-Date=20261218T232831Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD4A38FA00E2F679FFAC59BB0F12D3F1B0677D4F4D19F38C011F638D38E9AEEB)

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
