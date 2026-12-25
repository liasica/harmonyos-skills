---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/calendar-service
title: 注册并管理一键服务日程
breadcrumb: 指南 > 应用服务 > Calendar Kit（日历服务） > 注册并管理一键服务日程
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:26+08:00
doc_updated_at: 2026-04-29
content_hash: sha256:520ea0d816e902b9c91fad4477a034c1f612292de7fe92f5b4f84f5838cad769
---

## 场景介绍

Calendar Kit提供日程一键服务功能，比如一键入会、一键追剧、一键购物、一键查看等。注册日程一键服务后，用户可通过点击对应按钮拉起跳转链接，一步直达服务落地页，方便快捷。

## 服务器注册（配置一键服务跳转链接）

若需使用“日程一键服务”功能，需要按照以下步骤完成注册。

1. 进入[开发者管理中心](https://developer.huawei.com/consumer/cn/console/overview)，登录[企业账号](store-attribution-config-agc.md)（暂不支持个人开发者）。企业主账号无需手动添加权限；若使用团队成员账号，请确保使用企业主账号为其添加“小艺开放平台”的管理员权限，具体添加可见下图。

   选择团队账号，点击编辑，为对应的账号添加权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/OHL1HWy-RniAbOWHciZVgw/zh-cn_image_0000002840745779.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=08B6932A4D126E1E8A2E19FC8EE08AB45A49FE35AEF580280C34FA62634DC4F5)

   确认对应的信息后，点击下一步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/QB2ccVa1RguAP3OVcyNhCw/zh-cn_image_0000002840625789.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4FAC11A4AFAB22C321087D4D61C857CD4FE8F074D731C32C81B1C54C587A8E0)

   勾选小艺开放平台管理员，选择下一步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/u_mmi1o8Q_WAqUEmVVc9Bg/zh-cn_image_0000002812585932.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC6B077F432FE37DBA595B4A0CE9C469A83FE75E34A81C92A3C2C7A57A619DC5)
2. 登录成功后，在侧边栏菜单中**生态服务**下选择**智慧服务**，点击进入**小艺开放平台**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/hYRlwRGRQ5CXFJXM-blPpw/zh-cn_image_0000002812745936.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=7219F8F5B5350E6DC73E2ABE5FB4044949752040F353881F34EBFDE68A0F7399)
3. 进入页面后，选择右侧**资源管理**，点击选择**其他服务**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/CPFuHudYTJmY4yC4PhYW9A/zh-cn_image_0000002840745781.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA9E8895F96AECD173A9F0398CBBB5D2FBE5D9004BE4CEE8CAF35403B1C6B470)
4. 进入页面后，点击右侧**创建服务**按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/kI9ITJL8RsixZ3cOpHqYSw/zh-cn_image_0000002840625791.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C862186EA79D507F5B796877AB99901ED15025AF366A0B3C4236C80F35A98E3)
5. 选择服务模型。

   选择**自定义模型**，填写**服务名称**、**服务分类**、**默认语言**，点击**创建**按钮。

   **服务名称**：可由用户自定义，推荐使用“应用名+日历一键服务”的组合命名形式。

   **服务分类**：开发者根据实际业务类型自行选择。

   **默认语言**：由开发者根据业务选择配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/S6rSsKaRSYycgvQXo7SuTA/zh-cn_image_0000002812585934.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=0345E26B475C58D381C3603AD2BAFC302174DFECAF0348C24DDF86EDF1788428)
6. 创建完成后，填写服务的**基本信息**，点击**保存**按钮。

   **服务分类**：选择实用工具/日历。

   **服务版本号**和**版本描述**可由开发者自定义，平台审核不关注此信息。

   **服务分级**：由开发者根据业务选择配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/ylxq_NxZQvGoO9mierMPLQ/zh-cn_image_0000002812745938.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4FB927FEFAF4F42AB498EE97CF37AA05B25F898803C144266540F3253C7EFBE)
7. 填写**服务呈现信息**，点击**保存**按钮。

   此页面必填字段均由开发者根据业务选择配置。建议在服务预览处上传用户界面示意图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/-4tUGiEdQQqAsGFv6OrCcQ/zh-cn_image_0000002840745783.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDF8CD71A703AAE12CBDAC285966902FAC13843DB4AFA98B018673B7101A3A19)
8. 进入**配置**，选择**新增用户意图**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/gCQCAI4qTmyqBwpJJjf94g/zh-cn_image_0000002840625793.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9D7959D832B2088E498AEB6147C543CFA816748314478CDC4C7383EE09BB4E6)
9. 配置意图。

   1. 设置**意图标识**、**意图名称**和**意图分类**，勾选一键服务。意图分类选择“查日历”。
   2. 勾选一键服务之后，选择**服务类型**（请与Calendar Kit提供的日程服务类型[ServiceType](../harmonyos-references/js-apis-calendarmanager.md#servicetype)一致），点击**添加关联**按钮，输入**app包名**及**app名称**（请确保app包名及app名称准确匹配，否则一键服务无法生效）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/oE2aqlhdQiWMvusYITl-cw/zh-cn_image_0000002812585936.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A8FFC0B7A28301AFA3BAC5273D61499B7E34299FEA7C91DDDFDD275EFC6D5CE)
10. 配置意图的**实现类型**，选择**APK/RPK/FA/H5 link**，选择**新增实现**，点击**配置**按钮。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/VFmnk1CjRgiiYRhEBY1M5Q/zh-cn_image_0000002812745940.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=76D6F0FFCF19FD673E1549D2A289E8E217F420C997BCF93F3A17248102C76C13)
11. 进入新增实现页面，填写**基本信息**和**配置方式**后，选择**保存**。

    1. 填写基本信息。实现名称由开发者根据业务自定义，推荐使用“应用名+一键服务类型”命名。
    2. 选择配置方式，勾选**HAP LINK**。

       填写准确的**App名称**（若下拉菜单中无匹配项，可直接输入）和**App包名**。

       填写**跳转链接**，即用户在系统日历中点击一键服务按钮拉起的落地页；请勿打开**跳转参数**开关。

       **说明** 

       跳转链接为链接模板，实际[EventService](../harmonyos-references/js-apis-calendarmanager.md#eventservice)填入的uri需遵循此模板。例如，若填写跳转链接为“demo://mobile/player?params=”，则对应可匹配的uri为“demo://mobile/player?params=AAAABBBBCCCCDDDD”，其中“=”及“=”之前的部分为强校验，“=”之后的部分可由业务方根据需要自定义。

       其他必填字段，由开发者根据业务自行配置。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/N-KnUJspQpqt99aLnSqzpA/zh-cn_image_0000002840745785.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AEE35E950170270922B51E64B9B821AB385AD78C73A37051B360647D441737E)

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/5hy7Z9yaTAOpgf6c5gXWKg/zh-cn_image_0000002840625795.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEBB7419158D4A6B969D843BB6417EEE4929335C4DEEDBC0E1D5CE1DADEBBE39)
12. 完成以上所有配置后，切换到**发布**模块，点击**上架**按钮，等待后台审核后，完成意图发布。

**说明** 

若已完成上架的服务，支持根据上文步骤再次调整修改，修改完成后，点击**升级**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/DbiKWoxKS2-vuk3BIocRHQ/zh-cn_image_0000002812585938.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=129A06A2B724DE64CA65D2793019801683CAD61B22887945523ED4188BA61A72)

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
