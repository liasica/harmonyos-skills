---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/devicesecurity-deviceverify-activateservice
title: 开通Device Security服务
breadcrumb: 指南 > 系统 > 安全 > Device Security Kit（设备安全服务） > 开发准备 > 开通Device Security服务
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:09+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:433eed292b6e7653837b497e2a423cbad2cb3b1455a8308d69ce933ec805d3fd
---

在开通Device Security服务前，请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作，再继续进行以下开发活动。

**说明** 

Device Security包括应用设备状态检测、安全检测、可信应用服务、业务风险检测、数字盾服务，开发者请根据实际使用场景，选择开启某个或者多个能力开关。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择开发与服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/gjhDSU_6SF-0bBU2arwI7A/zh-cn_image_0000002815738324.png?HW-CC-KV=V1&HW-CC-Date=20261226T232809Z&HW-CC-Expire=31536000000&HW-CC-Sign=75598B08C2B08918A0EDFB8188A895A887702E05BD3219F2B74E6D97B6864FAC)
2. 在项目列表中找到需要开通Device Security服务的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/4cZwQ4VlT5GFARyqvAfyKw/zh-cn_image_0000002815578354.png?HW-CC-KV=V1&HW-CC-Date=20261226T232809Z&HW-CC-Expire=31536000000&HW-CC-Sign=78FAC48D8069650F9A025E20B20EC075C3B3BB386DD2FE6A4C4ACA03B41668F3)
3. 选择“开放能力管理”Tab页，找到需要使用的功能，点击左侧的按钮，开通相应的功能。

   * **应用设备状态检测**：勾选“应用设备状态检测”并点击“保存”，接入“应用设备状态检测”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/kVMUV50nTDKKQfwaZGLOrg/zh-cn_image_0000002843858097.png?HW-CC-KV=V1&HW-CC-Date=20261226T232809Z&HW-CC-Expire=31536000000&HW-CC-Sign=C06C2F0DD5450FB6432EA4AC834E562DA7D961571608FE5E5D2736853C895639)
   * **安全检测**：勾选“安全检测服务”并点击“保存”，接入“安全检测服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/wN9B-_6lQe2WYS4wvR9NZw/zh-cn_image_0000002843778117.png?HW-CC-KV=V1&HW-CC-Date=20261226T232809Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BF16766A4CA4B042F757C0C1DC34F1B4CE9A96108E16D6089847F891AAA24F7)
   * **可信应用服务**：点击“可信应用服务”右侧申请按钮，接入“可信应用服务”，审核通过后勾选对应服务并点击“保存”该服务配置。

     ① 点击“可信应用服务”右侧申请按钮，接入“可信应用服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/a7O9HdY0SMani5UT8AuIOA/zh-cn_image_0000002815738326.png?HW-CC-KV=V1&HW-CC-Date=20261226T232809Z&HW-CC-Expire=31536000000&HW-CC-Sign=0144BD6EBE776D14E9B87384E8059BF440AEA36FA9ABE122A3A9261F85E50A9E)

     ② 参考“申请原因”中的模板，提供申请必需的相关信息，包含申请使用的服务、使用该服务的场景，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/oTM1_l9dTiKxgE4IrbHOEw/zh-cn_image_0000002815578356.png?HW-CC-KV=V1&HW-CC-Date=20261226T232809Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4D5AD685E0C946C038480233736312D2A5A7E00600882A116917EAEE66E3081)

     **说明** 

     提交申请后，HarmonyOS开发者中心将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
   * **业务风险检测-涉诈剧本检测**：点击“涉诈剧本检测”右侧申请按钮，接入“涉诈剧本检测”，审核通过后勾选对应服务并点击“保存”该服务配置。

     ① 在申请“涉诈剧本检测”前，需要在[华为开发者联盟](https://developer.huawei.com/consumer/cn/)网站上注册成为开发者，并完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。

     ② 点击“涉诈剧本检测”右侧申请按钮，接入“涉诈剧本检测”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/0J02oeC_S9mL-pEa2Hnaag/zh-cn_image_0000002843858099.png?HW-CC-KV=V1&HW-CC-Date=20261226T232809Z&HW-CC-Expire=31536000000&HW-CC-Sign=C231B3540D8153D7B82DC80BA74B7A1C30497470EEB073C1EA7844B9C5965F8E)

     ③ 参考“申请原因”中的模板，提供申请必需的相关信息，包含Developer ID、公司名称、应用名称、申请使用的服务、使用该服务的场景，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/GRMrIiPASFqhb5aw0jmHcQ/zh-cn_image_0000002843778119.png?HW-CC-KV=V1&HW-CC-Date=20261226T232809Z&HW-CC-Expire=31536000000&HW-CC-Sign=8045D935FD7870321A88ED03CBB7B3A59A2405EAF01C0191965DE11392597830)

     **说明** 

     提交申请后，HarmonyOS开发者中心将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
   * **数字盾服务**：申请本服务前，需于[华为开发者联盟](https://developer.huawei.com/consumer/cn/)完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。认证通过后，您将在“开放能力管理”界面中查找到相应服务入口。

     ① 点击“数字盾服务”右侧申请按钮，接入“数字盾服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/8XSKg69QQWSiTl0dqqq3lg/zh-cn_image_0000002815738328.png?HW-CC-KV=V1&HW-CC-Date=20261226T232809Z&HW-CC-Expire=31536000000&HW-CC-Sign=94B5E0CEBBF3373AFC34DAFCC13CBE45195D51DC08E9026F0E89B7119B89F585)

     **说明** 

     请您在申请框填写“数字盾服务”申请原因和应用场景。HarmonyOS开发者中心将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。

     ② 审核通过后勾选对应服务并点击“保存”该服务配置。
   * **星盾机密风控引擎**​：在申请“星盾机密风控引擎”前，需要在[华为开发者联盟](https://developer.huawei.com/consumer/cn/)网站上注册成为开发者，并完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。

     ① 点击“星盾机密风控引擎”右侧申请按钮，接入“星盾机密风控引擎”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/bPLYxURZRvCzv8iJx_XCTw/zh-cn_image_0000002815578358.png?HW-CC-KV=V1&HW-CC-Date=20261226T232809Z&HW-CC-Expire=31536000000&HW-CC-Sign=399FDB3A0B897FC828B3F28CD505BBDF5D00848D957011EABA8E1168F8F95E6E)

     ② 参考“申请原因”中的模板，提供申请必需的相关信息，包含公司名称、应用用户规模、使用场景及用途，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/WtHRqHYqRs-o7ndKvryIsA/zh-cn_image_0000002843858101.png?HW-CC-KV=V1&HW-CC-Date=20261226T232809Z&HW-CC-Expire=31536000000&HW-CC-Sign=155A39000010FCED0B14828E94A74D1155D368D283961132653FC5A11D98BF42)

     **说明** 

     提交申请后，HarmonyOS开发者中心将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
4. 申请Profile（.p7b）文件，具体操作请参见[申请调试Profile](../app/agc-help-debug-profile-0000002248181278.md)。

   **说明** 

   在开通服务后，需要重新申请Profile（.p7b）文件。
