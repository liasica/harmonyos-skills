---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/location-apply-open-capability
title: 申请开放能力权限指导
breadcrumb: 指南 > 应用服务 > Location Kit（位置服务） > 开发准备 > 申请开放能力权限指导
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:14+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:1d1fe04a7be66578b9c8cc1896f577415b679171584ba97ca161345591822b53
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/_vlHuz8xSZmH4bu_dpqCJg/zh-cn_image_0000002806146432.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B8CAF2C65F4D646AC0F63DFBADC724ED8EB4F79DE4DED9359A06CAC912F6A2B)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/f87PZ5xmRCqk6bWuM9U45g/zh-cn_image_0000002834386191.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F8FF883C09402C61B96FF190FC2F9ABAF5FA0152F1AD0C901204096BC812D94)

返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/NCj0h7zISkWigssFqZwP9Q/zh-cn_image_0000002805986504.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=76BA1865A16C559CE7731AAA1A6B0947E56BDEEF4FC278D95A872EBB1472BAD4)

申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启室内高精度定位开放能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/AojpU3hFRbmxnNEdgVM3dQ/zh-cn_image_0000002834466187.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=251359C9C2350B8B0122430243709AE619B4197621ADC7975F6E9B37C72F9A80)

### 位置语义

为了更好的用户体验，系统侧对位置语义服务功能做了权限保护处理，使用相关接口开发者需先提交“位置语义”能力开关的申请。

若您的鸿蒙应用需感知用户周围的位置语义（如店铺、地铁站等）信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请位置语义功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“位置语义”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/eJ8z9_eoRl-UQGW6lFrzrA/zh-cn_image_0000002806146432.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB1E01137649C2FD913832897CEFE9BCDAB36E21D282C35A215F8073B166B038)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/R9csKWSxRTuyHg4_graBMw/zh-cn_image_0000002806146434.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=242AAEAD4447387258F33026D2C769D80646685A4E6751AB6750BB362693E78D)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/KkYvw6MwR_m2hoJkvaukVA/zh-cn_image_0000002834386193.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A7F3D3B468CD1476853AFA6196A4F78482368C8D33A0AC26564FF8E712D1E1B)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启位置语义开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/HxIvVvJ4TMyOSUqRKErpFQ/zh-cn_image_0000002805986506.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=56C868A69367D32B0A30519B345A47FF0C9ED29878BFCB31303E6C2670284D98)

### 围栏后台唤醒

基于安全考虑，系统侧对围栏后台唤醒功能做了权限保护处理，使用相关接口开发者需先提交“围栏后台唤醒”能力开关的申请。

若您的鸿蒙应用在后台状态下需要接收用户进出围栏的事件通知，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请围栏后台唤醒功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“围栏后台唤醒”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/1lllJanUTNyjd4fMmmLJrg/zh-cn_image_0000002806146432.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=54583E8F581B0E8CC59D6F8F598B4A4FFDF83D9B4C8664421730ABDD729575E2)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/6zoSizWtTAS7YfyTNpva9Q/zh-cn_image_0000002834466189.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACD471FC5CE8FD4D234F5CFCB59E1C2869344820844887AC8E7A5D2EE5CA5015)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/nSETF19fQWOTwLV8rbAQrw/zh-cn_image_0000002806146436.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=69D99357E6588E3D680C552E6224A2A669474C5A3F18BA72300680F0D168B815)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启围栏后台唤醒开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/o5lwCgmxQfqaQ0XYooiogQ/zh-cn_image_0000002834386195.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=A066687FCB7350E6BDF8FCF74F671CACCCAAFC9D938F8851D2735467B5264C44)

### 获取蓝牙扫描信息

基于安全考虑，系统侧对获取蓝牙扫描信息功能做了权限保护处理，使用相关接口开发者需先提交“获取蓝牙扫描信息”能力开关的申请。

若您的鸿蒙应用需获取用户周围的蓝牙扫描信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请获取蓝牙扫描信息功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“获取蓝牙扫描信息”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/8U3p7y2XQR2zRptr724Plg/zh-cn_image_0000002806146432.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD752FBB2E736EE4B7F3B659B3B795E2EE18EEB398E9FE27D53BEB1527796B47)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/ATQlq0bMRnmw9_9FclHl5w/zh-cn_image_0000002805986508.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=F28232254A1ECF931EAF741680A03A8CE1497E6E007FBFDD99809ADA89671CF8)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/OYomMDjcQLiZL_fXCFw2eg/zh-cn_image_0000002834466191.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=1161213E7B8EE3A0EDF314AA2F8D82576AD1E49BC4B0BCBBC70E4E6F94A11DB5)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启获取蓝牙扫描信息开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/Nh_8IYzGSU2De-DsrX93XQ/zh-cn_image_0000002806146438.png?HW-CC-KV=V1&HW-CC-Date=20261215T145813Z&HW-CC-Expire=31536000000&HW-CC-Sign=215F0B81B6D3F71B46F8C229D358C1CB9AAE85F22537132920F4BD052CABC62C)
