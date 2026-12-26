---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/location-apply-open-capability
title: 申请开放能力权限指导
breadcrumb: 指南 > 应用服务 > Location Kit（位置服务） > 开发准备 > 申请开放能力权限指导
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:01+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:f21e0272c515fa1f59cf84ab16441864a80b92f9fcbefd8eab21e9ad7277e731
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/V2sG68jPROKH3OTPu5_9FA/zh-cn_image_0000002843778861.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=965E9727400AEF676B4BC28D491964D918783C80B366622A38F376392620FAA8)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/AastypjBQNec06kK-RaIig/zh-cn_image_0000002815739070.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB9A4DE19E8102929AAE54D5D7658F90A27F3480546F2A1C81CF1B3139955B25)

返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/m1KowyvEQwO-0UpreIH18g/zh-cn_image_0000002815579100.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7C107376F843206FF762C0E4B0FF736498FACD1A59C085F62EB82270A5BE63B)

申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启室内高精度定位开放能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/hf0WyEH5STSvZOMQWBa7NA/zh-cn_image_0000002843858843.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E1B548DCBDA5A3153D8C9211A5ECBADF23535D37B100D30C314D616B0B53422)

### 位置语义

为了更好的用户体验，系统侧对位置语义服务功能做了权限保护处理，使用相关接口开发者需先提交“位置语义”能力开关的申请。

若您的鸿蒙应用需感知用户周围的位置语义（如店铺、地铁站等）信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请位置语义功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“位置语义”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/N5lvlIQ9TM-8E5Zc5yQuaQ/zh-cn_image_0000002843778861.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE289B919ED78573ACD462B6B9C0F5092EA766D975E027CF7AAC634AF3FCCA51)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/s6b_Kp6LTy-3IaeTpVUFaw/zh-cn_image_0000002843778863.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=19EC7715BEA328053027EDA4E91BF24347FC21569E210AFF2785AD98CA0DEFDE)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/XWn9UZa9TpWvN-MWU5azlQ/zh-cn_image_0000002815739072.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=13C3EC4CD41531B43604BFB73B2EA90D9A9F734B89F9933012EE0F658CAEEE32)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启位置语义开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/Hiz6JzCzRauJ2jGZf-itJQ/zh-cn_image_0000002815579102.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA1EFED26C22273B5B5C3FA25A380697B1BB1696D44F9F54CDD575FD29CFC92C)

### 围栏后台唤醒

基于安全考虑，系统侧对围栏后台唤醒功能做了权限保护处理，使用相关接口开发者需先提交“围栏后台唤醒”能力开关的申请。

若您的鸿蒙应用在后台状态下需要接收用户进出围栏的事件通知，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请围栏后台唤醒功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“围栏后台唤醒”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/mxn3sJPgQleoBW8BqmgmVQ/zh-cn_image_0000002843778861.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DA230868E0B17F393360E6555734F05208B91100FE57691775074AC6CCFEBBA)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/iIbR7Ix8QbWVeYkQyADs6g/zh-cn_image_0000002843858845.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A4E650722AFAA0C9D1BCEC01E91181C7607C612F920E31CCC61860B3CE648E6)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/vI9jW37XQem8CFvVcBkvgg/zh-cn_image_0000002843778865.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=9572364DA10C1F6CB03FA47CBBAF0909EA826951AFF10A085C6B6778B5BCFC55)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启围栏后台唤醒开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/GDVqt1ZKSMi61pqvd8p5Og/zh-cn_image_0000002815739074.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E73C39D8C544081BC34CBBCCF0109419CFB96F14749C7E1CCBEE3AB8F0F00C5)

### 获取蓝牙扫描信息

基于安全考虑，系统侧对获取蓝牙扫描信息功能做了权限保护处理，使用相关接口开发者需先提交“获取蓝牙扫描信息”能力开关的申请。

若您的鸿蒙应用需获取用户周围的蓝牙扫描信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请获取蓝牙扫描信息功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“获取蓝牙扫描信息”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/MutYsWS7RR6ei5kH_1Ds6w/zh-cn_image_0000002843778861.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=E476001AC9FB39BD87FD3F8363FB8A93B14FFFF5066A3F0FCB4D0874CBB2E469)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/tTEzY6q2SEKvnSzugnrjAQ/zh-cn_image_0000002815579104.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=58038CC2ED63DF6A06CA9AD9E8D6E0A3BBF7A691F41149B5B074D00AD4A59A7B)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/QBwMYaa9TDyuxgms7fxCcQ/zh-cn_image_0000002843858847.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C8FF1A6205659103929BEC65ACBCB79418EBF11E49AF77A55614B28243CD62B)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启获取蓝牙扫描信息开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/_euYmuAVS4mqQ2Iipi5knw/zh-cn_image_0000002843778867.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD449DF9552830E9D7725589F3344785DD418944F839D44985E44AFAFACBC7C8)
