---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/location-apply-open-capability
title: 申请开放能力权限指导
breadcrumb: 指南 > 应用服务 > Location Kit（位置服务） > 开发准备 > 申请开放能力权限指导
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:39+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:c17742f5b0c5426ccb320206590aef0fb4e2707d5d3e85b42f242765889d01b1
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/DQkVnq2XQNWSq8wdoaBd2g/zh-cn_image_0000002797992814.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D92FADFEB188C1F7A911AB00EAEAD9CAB615F67AD944F03AC1D430411D95DA0)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/91wUkqljQyG0qKSIwAjpnw/zh-cn_image_0000002826632681.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=F21724697F080094D4ED1F515BECC730B5C4881829B9E7F696F33D0CD7B1BA73)

返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/qahzaOCLQ5aILS7vYeJkRA/zh-cn_image_0000002826512739.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=185CB98BF4A67A9BB438D577104464BD35281C4ADF69FA65226186DD9273328C)

申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启室内高精度定位开放能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/RIloP02yQC6EHxA-we4CFg/zh-cn_image_0000002798152744.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=AACB9E2190E96E96C75FBD288DE2B6B3E5F92175816BB9F1238F5A0657204DB3)

### 位置语义

为了更好的用户体验，系统侧对位置语义服务功能做了权限保护处理，使用相关接口开发者需先提交“位置语义”能力开关的申请。

若您的鸿蒙应用需感知用户周围的位置语义（如店铺、地铁站等）信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请位置语义功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“位置语义”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/Krytbdy5RCiRubZTGy1yXA/zh-cn_image_0000002797992814.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C023F5D2C7CDA1A4B35552A0AF961A82A83A4F3889C6F7F89C48A2346656BED)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/-pNAKjY8Q8inthiwj2SUFw/zh-cn_image_0000002797992816.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=C64D8A52D4C6AE6C7DE43E4DB4B85636D0CD3DE0C6296A43891161133F3ECCE8)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/EhahdMZeTjq4ZB22iIZWMg/zh-cn_image_0000002826632683.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8D8EDBE9F8690188B5AB8B1B8548A728554D5D007708BBA7FEC020F5A33CCB1)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启位置语义开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/dNB9raHDRdSChFUNUsn0CQ/zh-cn_image_0000002826512741.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC2C80AD5600ADF79182B5AA29A5AFC690CE43A5A6DEF270CB177011A32EA22F)

### 围栏后台唤醒

基于安全考虑，系统侧对围栏后台唤醒功能做了权限保护处理，使用相关接口开发者需先提交“围栏后台唤醒”能力开关的申请。

若您的鸿蒙应用在后台状态下需要接收用户进出围栏的事件通知，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请围栏后台唤醒功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“围栏后台唤醒”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/Yi3a2wbARouFexU0gZgRNg/zh-cn_image_0000002797992814.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DA305A78F038550EC74AE2943085B3579A715070559A0A01F7D4F73F1B6382D)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/UHOjpqEySsu5z_pWeULNww/zh-cn_image_0000002798152746.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D844A0C366DB8FD0A3BB8CE64757CC4DD8ABA83A94D19545BEC7D957D510997)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/KvmeohEERMCR0x2zVUDCMA/zh-cn_image_0000002797992818.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F01153B55A3E15C8F52C87A3CA3F61278DB00D6180137D9AA3D547DA9C47EE3)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启围栏后台唤醒开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/RkrOT5N6QBeTJYTqPUDRYA/zh-cn_image_0000002826632685.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=10E46C485F3A625A530E523567ECBD5584034320FDDEE875748D8E2D57BC3A46)

### 获取蓝牙扫描信息

基于安全考虑，系统侧对获取蓝牙扫描信息功能做了权限保护处理，使用相关接口开发者需先提交“获取蓝牙扫描信息”能力开关的申请。

若您的鸿蒙应用需获取用户周围的蓝牙扫描信息，请在申请通过后，再使用该能力。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表选择项目，并在应用列表下选择需要申请获取蓝牙扫描信息功能的应用。
3. 进入“项目设置 > 开放能力管理”页面，选择能力名称为定位服务（HarmonyOS NEXT），然后点击“获取蓝牙扫描信息”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/0dl2BpIeSuSHUhSIyDZ6ww/zh-cn_image_0000002797992814.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=90158CBA0DEE0FC9DCCCEB95F0ACF0F2FB5A641AE3632FE223F0A9383B74B01A)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/3aBsSEcjRk2VR3tYxAUjQw/zh-cn_image_0000002826512743.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E7B0BFDE176D5439376ABFEA61FA4185416054AC20F840C81365763A75A61C5)

   返回“开放能力管理”页面，原“申请”变为“申请中”，1~3个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/2LbP9o1tSgW4xfh4YXisvA/zh-cn_image_0000002798152748.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE88ECB73B8F5B82061AB6453A1A7E0439DFB3CFAB4EE716ED48DDB763753256)

   申请通过后，互动中心会发送通知给您，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启获取蓝牙扫描信息开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/auVKvlFNR3uWgr3IFN6PMw/zh-cn_image_0000002797992820.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F0A260A99655B377FDA55D6F5CD2899D055B1FF99A9A8C10466076B741E462F)
