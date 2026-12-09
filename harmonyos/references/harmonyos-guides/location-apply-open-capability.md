---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/location-apply-open-capability
title: 申请开放能力权限指导
breadcrumb: 指南 > 应用服务 > Location Kit（位置服务） > 开发准备 > 申请开放能力权限指导
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:45+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:b5fc747d996667b9399b32812291ddc98c68f1dad1ff9fdf5fedd0762b6efa4d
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/Er8b9K4uROmGQzHe3v_P0A/zh-cn_image_0000002801148232.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=12984644BC79E53FF7FD97053EFA47411AA4BC035C1C97EC02A0DAD10CAFD2BD)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/a1v_X-sYRo2kq9zMcigg7w/zh-cn_image_0000002829708087.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=820012227227D58E9598529EA623B871C4CB0C6B9E010A431FA485A9BE6D74F9)

返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/hM6ilzM8TSKlKtYAMD603A/zh-cn_image_0000002829748029.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=E27B1350B11EB2F2554618F65BA13D2FBA2198F6C27CF80F922BAE6DB70A72A6)

申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启室内高精度定位开放能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/ZfIQADd7TiSjXPYf3zKu8w/zh-cn_image_0000002801308174.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CBB2F6E33185EE71B468FF80495F22771594BBFDFE842D691D68D8D8F3FE0A9)

### 位置语义

为了更好的用户体验，系统侧对位置语义服务功能做了权限保护处理，使用相关接口开发者需先提交“位置语义”能力开关的申请。

若您的鸿蒙应用需感知用户周围的位置语义（如店铺、地铁站等）信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请位置语义功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“位置语义”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/e09c5yLdQjSra4J-pSwz9g/zh-cn_image_0000002801148232.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDB1670B5110E213893B41BFB90AA66C5D3BFCA39C440B084EFECE294BF957AF)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/SG0DHP63RYGXpTnelOb60A/zh-cn_image_0000002801148234.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=18BCFADEDC19346806FDB8B43D4F2689CBC1DEC1BCE5C5340E4FBD3D141F5DAA)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/07JqFX0ARGq8_wd6cxBH8A/zh-cn_image_0000002829708089.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D3CBF6499120DBADFE06C8043072ABD22BDFA0B228C34879A8F3F75F501AEBF)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启位置语义开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/UVmXiVXEQGuLobUokiNaJg/zh-cn_image_0000002829748031.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB27E2F1A6A2D183C4AA406F68F856A939929179B707ECB565AF1C5AEAFA2E0F)

### 围栏后台唤醒

基于安全考虑，系统侧对围栏后台唤醒功能做了权限保护处理，使用相关接口开发者需先提交“围栏后台唤醒”能力开关的申请。

若您的鸿蒙应用在后台状态下需要接收用户进出围栏的事件通知，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请围栏后台唤醒功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“围栏后台唤醒”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/KDWIZeJXQQK5tt1ZN-dJLA/zh-cn_image_0000002801148232.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=D99BE99D530388D07B731AFD0C3B86C2B3FB63AEAFD5DCE941AD553B1CF4239C)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/uK0E3WZaTjSB7XUp_GJjNg/zh-cn_image_0000002801308176.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1BDF47C5D0F7FEF3123ED15C0E9487C3529B34ECF7EF51AD541A7946996236F)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/nnls1c73RO6F0XTQWWHTzQ/zh-cn_image_0000002801148236.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE29C4F191540A56064490BCA58C47E0B3A49A08117F143C1920CE29B7915120)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启围栏后台唤醒开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/9sWK-4PlQimrOdFqYwax6A/zh-cn_image_0000002829708091.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB8E91EC7FC0FCC2EDBD02DE07E13C623B948A9771C5DA0F718BBD0B6E69CA7A)

### 获取蓝牙扫描信息

基于安全考虑，系统侧对获取蓝牙扫描信息功能做了权限保护处理，使用相关接口开发者需先提交“获取蓝牙扫描信息”能力开关的申请。

若您的鸿蒙应用需获取用户周围的蓝牙扫描信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请获取蓝牙扫描信息功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“获取蓝牙扫描信息”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/MSzB-kpFQ9ehEPeEOBVfZA/zh-cn_image_0000002801148232.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C76916BB5DF34D1D30EB6C77158B721C3AC6958D5C5B452F80C1A187A536CF4)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/gcdU4ZoDQvCf98buO1pxVQ/zh-cn_image_0000002829748033.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FF17E5667F01F0A0F642E725A4914248B4A9954047449AF1A88B66F21816AFB)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/yu-BwJv8Qbe73kcBYCU4kg/zh-cn_image_0000002801308178.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A6817CC9983E69730A7FD21BEB108ABCF8DB341DF7FAC1F3DB9685F0E00D762)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启获取蓝牙扫描信息开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/QlUc1ydfRf-hGk3vLT1L4w/zh-cn_image_0000002801148238.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=D51409E566E7955E3F9043BA5C569B1B6F7F5046858B30632995C46D5EDCFBB6)
