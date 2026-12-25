---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/devicesecurity-deviceverify-activateservice
title: 开通Device Security服务
breadcrumb: 指南 > 系统 > 安全 > Device Security Kit（设备安全服务） > 开发准备 > 开通Device Security服务
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:43+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:8324e4d8781141f4ecc4dda3cacf5091319a09a0f8653c5b7b3a3fbc3231305d
---

在开通Device Security服务前，请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作，再继续进行以下开发活动。

**说明** 

Device Security包括应用设备状态检测、安全检测、可信应用服务、业务风险检测、数字盾服务，开发者请根据实际使用场景，选择开启某个或者多个能力开关。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择开发与服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/87mQ9aQMRNyizYRh1NMn7w/zh-cn_image_0000002812745372.png?HW-CC-KV=V1&HW-CC-Date=20261224T235943Z&HW-CC-Expire=31536000000&HW-CC-Sign=6013ADDAE8588FB62D96B3AD31780FAC6D8BF85619D33CCF3757BEABAEC44887)
2. 在项目列表中找到需要开通Device Security服务的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/A09NH295S1OGgvWdpK_4mg/zh-cn_image_0000002840745217.png?HW-CC-KV=V1&HW-CC-Date=20261224T235943Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D3A72846ADCAA11F95E13C07082C83DF9C60179FDB6F53C5E35399318434DB7)
3. 选择“开放能力管理”Tab页，找到需要使用的功能，点击左侧的按钮，开通相应的功能。

   * **应用设备状态检测**：勾选“应用设备状态检测”并点击“保存”，接入“应用设备状态检测”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/CUJNriVDQ-GNhxOAT9eFag/zh-cn_image_0000002840625227.png?HW-CC-KV=V1&HW-CC-Date=20261224T235943Z&HW-CC-Expire=31536000000&HW-CC-Sign=24ECA7EC3A443FC068D8975C82EE7A40472C22AC4039C4E0B623978049525AEA)
   * **安全检测**：勾选“安全检测服务”并点击“保存”，接入“安全检测服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/BbelD9P0QXCYzuxSksmLlw/zh-cn_image_0000002812585372.png?HW-CC-KV=V1&HW-CC-Date=20261224T235943Z&HW-CC-Expire=31536000000&HW-CC-Sign=32F70709C66A38978C879372E3C75E3620E4D5484C23D0EC58B56CFE163E3299)
   * **可信应用服务**：点击“可信应用服务”右侧申请按钮，接入“可信应用服务”，审核通过后勾选对应服务并点击“保存”该服务配置。

     ① 点击“可信应用服务”右侧申请按钮，接入“可信应用服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/NWxlPC0oTGS80ea8_RaNWA/zh-cn_image_0000002812745374.png?HW-CC-KV=V1&HW-CC-Date=20261224T235943Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCE852CE61AABE078B414593476D2408271EEADCF569962A914D3CB4E4ADD793)

     ② 参考“申请原因”中的模板，提供申请必需的相关信息，包含申请使用的服务、使用该服务的场景，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/XPyl_-bjQ0-ft_EjGJPNQQ/zh-cn_image_0000002840745219.png?HW-CC-KV=V1&HW-CC-Date=20261224T235943Z&HW-CC-Expire=31536000000&HW-CC-Sign=A266969099D78D5BC789CA18A3F754664B3FCD5FCFA64328EE9092D28950434E)

     **说明** 

     提交申请后，HarmonyOS开发者中心将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
   * **业务风险检测-涉诈剧本检测**：点击“涉诈剧本检测”右侧申请按钮，接入“涉诈剧本检测”，审核通过后勾选对应服务并点击“保存”该服务配置。

     ① 在申请“涉诈剧本检测”前，需要在[华为开发者联盟](https://developer.huawei.com/consumer/cn/)网站上注册成为开发者，并完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。

     ② 点击“涉诈剧本检测”右侧申请按钮，接入“涉诈剧本检测”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/uZp5ZklpRgOrjOQWkhfGcw/zh-cn_image_0000002840625229.png?HW-CC-KV=V1&HW-CC-Date=20261224T235943Z&HW-CC-Expire=31536000000&HW-CC-Sign=36E3AE21830E48AABC6F81C17A95256E2A75FE40F549C952ADD7DF31EB58BBA6)

     ③ 参考“申请原因”中的模板，提供申请必需的相关信息，包含Developer ID、公司名称、应用名称、申请使用的服务、使用该服务的场景，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/KneYnz9CS-afgDjidjNDoQ/zh-cn_image_0000002812585374.png?HW-CC-KV=V1&HW-CC-Date=20261224T235943Z&HW-CC-Expire=31536000000&HW-CC-Sign=D525A73C18550A74FB19A0A7D95749D41BF00E40338A07A0FE78AF5A54509FA8)

     **说明** 

     提交申请后，HarmonyOS开发者中心将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
   * **数字盾服务**：申请本服务前，需于[华为开发者联盟](https://developer.huawei.com/consumer/cn/)完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。认证通过后，您将在“开放能力管理”界面中查找到相应服务入口。

     ① 点击“数字盾服务”右侧申请按钮，接入“数字盾服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/WU9kvqUnSl-hS1_FSnvSPQ/zh-cn_image_0000002812745376.png?HW-CC-KV=V1&HW-CC-Date=20261224T235943Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B2B27CEE59070C973A3230E1D2C2A03D5239D6CE27391396F9B11F47CBF4642)

     **说明** 

     请您在申请框填写“数字盾服务”申请原因和应用场景。HarmonyOS开发者中心将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。

     ② 审核通过后勾选对应服务并点击“保存”该服务配置。
   * **星盾机密风控引擎**​：在申请“星盾机密风控引擎”前，需要在[华为开发者联盟](https://developer.huawei.com/consumer/cn/)网站上注册成为开发者，并完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。

     ① 点击“星盾机密风控引擎”右侧申请按钮，接入“星盾机密风控引擎”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/X5YBI5DNS0GnD6XZemHdww/zh-cn_image_0000002840745221.png?HW-CC-KV=V1&HW-CC-Date=20261224T235943Z&HW-CC-Expire=31536000000&HW-CC-Sign=AABD330482D29C87E19F3A78F96CE2B65403658A89B754046A9E203808BEF5FB)

     ② 参考“申请原因”中的模板，提供申请必需的相关信息，包含公司名称、应用用户规模、使用场景及用途，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/nvwUb-2gR6WeXq6B_3Cakg/zh-cn_image_0000002840625231.png?HW-CC-KV=V1&HW-CC-Date=20261224T235943Z&HW-CC-Expire=31536000000&HW-CC-Sign=196814CF6C5CD266262FAC2E32AF85D2E222458012771E323DED52FF60B50FAF)

     **说明** 

     提交申请后，HarmonyOS开发者中心将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
4. 申请Profile（.p7b）文件，具体操作请参见[申请调试Profile](../app/agc-help-debug-profile-0000002248181278.md)。

   **说明** 

   在开通服务后，需要重新申请Profile（.p7b）文件。
