---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/location-apply-open-capability
title: 申请开放能力权限指导
breadcrumb: 指南 > 应用服务 > Location Kit（位置服务） > 开发准备 > 申请开放能力权限指导
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:35+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:94d1545c582c1fea6226af52c1b36182f2001f6e96e9b0080fc5eb0e4eca2867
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/IJaC3WB3QTefnWi1lFiIfw/zh-cn_image_0000002840745963.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=27CFE506AAFE7DD545E411DB0D9BDAB15FBBBB0C013B0EE465B68204E19E414A)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/FkzZUZRAQfCeF7NDJKtF6w/zh-cn_image_0000002840625973.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=B75FACC20C8544C318A760ACC63937D73B7341875D42121465DB957E2CF45736)

返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/A05Kkrw2TQ-STQSklAvVog/zh-cn_image_0000002812586118.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=F48A646FFA3F2061827F860E619A3489BC1A0AF8169DB19F7104EC01B7F061B5)

申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启室内高精度定位开放能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/62t_1D12TY6kNN7H3XQy4w/zh-cn_image_0000002812746122.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC3FD37585807E9615BD03B155A50C5144E6555C68E8B6569BA1CD0A25A808C9)

### 位置语义

为了更好的用户体验，系统侧对位置语义服务功能做了权限保护处理，使用相关接口开发者需先提交“位置语义”能力开关的申请。

若您的鸿蒙应用需感知用户周围的位置语义（如店铺、地铁站等）信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请位置语义功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“位置语义”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/eLkiDdMhQc68BGIY-bj-cw/zh-cn_image_0000002840745963.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D806701C58DBD177984B61E9DE8F773A89216E71144E241A1EA20479BE6CE2A)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/q2EBmNqdTxSB6lz9a8QNpw/zh-cn_image_0000002840745965.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4A312566D6F22726E4C227ED4061EAFF2A3A851AF4BECE75699EC412E1CAF5C)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/z49t623NSe6A1_ZQrxQjoA/zh-cn_image_0000002840625975.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=555B27FC8976F84A8A10A1A1AB7E2C63791C9A3AA6A05D0D3B34A5918AC6EA47)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启位置语义开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/3SsVURORSHOcXrPZxO4zRQ/zh-cn_image_0000002812586120.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=6873D4E185E2E3072AE9746F2EC2A3F87AB7A6E7CDC879B045F73D946B74C6C7)

### 围栏后台唤醒

基于安全考虑，系统侧对围栏后台唤醒功能做了权限保护处理，使用相关接口开发者需先提交“围栏后台唤醒”能力开关的申请。

若您的鸿蒙应用在后台状态下需要接收用户进出围栏的事件通知，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请围栏后台唤醒功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“围栏后台唤醒”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/QEtzrq6jTC6wj9tcEaMoog/zh-cn_image_0000002840745963.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=E13D628FE202CB645CA7D5EF3E7387DAC3151481F60217C8D0C8F4F1218A6F55)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/qLKMDwJfTwW4s56AnpaWug/zh-cn_image_0000002812746124.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=68C24E0963882EB93787430E46485EB24F2912652A64341B11236DEB49F7A3A2)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/_i4bggxFT46pQymaw1Rujg/zh-cn_image_0000002840745967.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=D25CEF3287170FAA7E034D1D59137CB0F9D2C00A6C634356E2BFA0D5001CB27D)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启围栏后台唤醒开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/JZvH2paMQRiuewDYjRACZw/zh-cn_image_0000002840625977.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F60D1CA9DE863C6EBC8ED534D4B21E54905AE68F95E823CB5457E84088CE3C3)

### 获取蓝牙扫描信息

基于安全考虑，系统侧对获取蓝牙扫描信息功能做了权限保护处理，使用相关接口开发者需先提交“获取蓝牙扫描信息”能力开关的申请。

若您的鸿蒙应用需获取用户周围的蓝牙扫描信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请获取蓝牙扫描信息功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“获取蓝牙扫描信息”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/tuV49qnZTdmz2ExLeBRzyw/zh-cn_image_0000002840745963.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7EBE2A109A2C62DEA681FF2862FD371385B0C234B863D081444ACCA6D496F81)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/59wMWVrZSRCAz1TiBeeeSQ/zh-cn_image_0000002812586122.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=75BB90B9B4EB551B624D0A22DEA1F84BDD5A15B8B65D93C7E0D384A01ADD3489)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/V1vcaKPrRkGuQ3e2xST-ZQ/zh-cn_image_0000002812746126.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE5998A1FC590905DF36520CA74367DD2220CE8E8A53E0CF4EE644D5CEDCBE5B)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启获取蓝牙扫描信息开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/MdNaRdtXRJiHGIbr4Lasag/zh-cn_image_0000002840745969.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=47D5385CEABA7EBD8DCE80053618F03D2CCD39A2B7B68438D58258604717B6F9)
