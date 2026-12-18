---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/location-apply-open-capability
title: 申请开放能力权限指导
breadcrumb: 指南 > 应用服务 > Location Kit（位置服务） > 开发准备 > 申请开放能力权限指导
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:42+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:ce6330e38883c5b6dd2ce089090fb985852ffade5c4ead1ea0c02a4891785d04
---

## 开放能力申请准备

请先参考[应用开发准备](application-dev-overview.md)完成基本准备工作，再继续以下开放能力准备项。

本文涉及的开放能力仅面向已完成企业实名认证的开发者开放，暂不支持个人开发者申请。

企业开发者需根据实际业务场景提交申请，经审核通过后方可使用相应能力。

### 室内高精度定位

为了更好的用户体验，系统侧对室内高精度定位服务功能做了权限保护处理，使用相关接口开发者需先提交“室内高精度定位”能力开关的申请，请在申请通过后，再使用该能力。

室内高精度定位仅支持商场、高铁站、机场和医院等场所，支持的建筑列表如下。

[支持室内定位建筑列表](https://openlocation-portal-drcn.partner.petalmaps.com/indoormap/index.html#/homePage)

在这些建筑中支持楼层识别，定位精度约10~20米左右。

未开通室内高精度定位服务时Location Kit仍然支持在室内场景进行网络定位获取定位结果。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请室内高精度定位功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“室内高精度定位”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/mucgInfDReivc8rUzFY7NA/zh-cn_image_0000002838484899.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=89F91E57DDF616DA84B06F1AF8B465C924D5B60B96A9E5984CB4B758364C4F0D)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/6izxwFqfTQeVyw36jKZVNQ/zh-cn_image_0000002810364972.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=3292F799799EEB3187B21EEE5F3D5401404CC72A7B409142D4E758331ADA2104)

返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/ABnsrjkMS6yb5Tf7daGSIw/zh-cn_image_0000002838524871.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=D88C7CE5AA2C3AD36AA6C9E6940676512C16CB3395EA5804D7114DA74E32CC48)

申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启室内高精度定位开放能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/w8W6jW23QtyK5SGstlAY0Q/zh-cn_image_0000002810524968.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=30F0CC854D72A48A5BB396A3604169C1653EB19FBB88FEEE7BAA33A99FFC6672)

### 位置语义

为了更好的用户体验，系统侧对位置语义服务功能做了权限保护处理，使用相关接口开发者需先提交“位置语义”能力开关的申请。

若您的鸿蒙应用需感知用户周围的位置语义（如店铺、地铁站等）信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请位置语义功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“位置语义”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/_b6PvCiXShKGwPoLfuMlJA/zh-cn_image_0000002838484899.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEB96F5C243557E0161C9276EDAFBEA167F47CD50F1B117C9BBA88115B7C9749)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/W3eHu0-lRXy11WLvHAP9vg/zh-cn_image_0000002838484901.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=25486320134C0A2DD78CE4F734759381360C6E617C3FF1D13D87452C55878262)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/J3lLkVqyTr21-rF0XnUF3g/zh-cn_image_0000002810364974.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=199BE5912F81D93AA14526DF877E28B05342E167E7821CE3E4FEB362481A07CC)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启位置语义开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/kvt-lqcfTGqsZp4X9wrhaA/zh-cn_image_0000002838524873.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BE6C13F0F002F59B070BD28B4224E963D1BF0B5DF230A1F45871A7CBF6606CD)

### 围栏后台唤醒

基于安全考虑，系统侧对围栏后台唤醒功能做了权限保护处理，使用相关接口开发者需先提交“围栏后台唤醒”能力开关的申请。

若您的鸿蒙应用在后台状态下需要接收用户进出围栏的事件通知，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请围栏后台唤醒功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“围栏后台唤醒”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/e8ASxa-9T5yoa4_iU3pEUA/zh-cn_image_0000002838484899.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=0612A89C0D83DC9582D653268B620887734963364430367D59CD86DDC820DEEB)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/yZzbe4kxQzWXbuwauvyMfg/zh-cn_image_0000002810524970.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=8469F7C6914A24F1D9D0BC761007FCD84B756C252C09E85A392FFDE35D81D9B5)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/AIyRLMhDRhuFSjLxQwnoqg/zh-cn_image_0000002838484903.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=B56AF6CB3B73AEBAFFA816A1B8A6F0890E503285D0305B0D4B4134A49D7DA750)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启围栏后台唤醒开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/RhbEJywTTci8UWkhDorE_A/zh-cn_image_0000002810364976.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC8BF4B1B0158D7FF7401F29948FFB7745223EEB06965B2967B7DB7D0A4B2E2E)

### 获取蓝牙扫描信息

基于安全考虑，系统侧对获取蓝牙扫描信息功能做了权限保护处理，使用相关接口开发者需先提交“获取蓝牙扫描信息”能力开关的申请。

若您的鸿蒙应用需获取用户周围的蓝牙扫描信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请获取蓝牙扫描信息功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“获取蓝牙扫描信息”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/kncVBohvSS6_BLHgl6o1bA/zh-cn_image_0000002838484899.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB2B309F22C9E06650A0AFA9CB0F5B2473AACDC4FEC0BCD9F638B0811AA0CB17)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/J8UO5a3zQSqJ6arKJHog_A/zh-cn_image_0000002838524875.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=7507B0847692D9D93A816913A3E5E386C1F523792B80B4CEA34500B40C96E637)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/2Zy9rq-vQBqz9VCMabwTwQ/zh-cn_image_0000002810524972.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AA9BC444685D0ADC2326A4B11D3E0BF90704B7EEE8912099977D4B34BF7AB1A)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启获取蓝牙扫描信息开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/SifOKI0-SmODLY4cDho20A/zh-cn_image_0000002838484905.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=AABC8227FD58AAEBFC5398A80896075216E1D06466AF959F1F3DC7AC72073BA2)
