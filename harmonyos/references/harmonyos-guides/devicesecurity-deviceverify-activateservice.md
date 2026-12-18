---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/devicesecurity-deviceverify-activateservice
title: 开通Device Security服务
breadcrumb: 指南 > 系统 > 安全 > Device Security Kit（设备安全服务） > 开发准备 > 开通Device Security服务
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:40+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:50b965311623952bad54a20f3feef67793987b8e3377b164823f5db6996583f2
---

在开通Device Security服务前，请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作，再继续进行以下开发活动。

**说明** 

Device Security包括应用设备状态检测、安全检测、可信应用服务、业务风险检测、数字盾服务，开发者请根据实际使用场景，选择开启某个或者多个能力开关。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择开发与服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/47rjT-dLTQ2pJ8oXNxxtHg/zh-cn_image_0000002810524222.png?HW-CC-KV=V1&HW-CC-Date=20261218T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B98D907BAB4209443409B35F2B7EE1D939C783FDDA6C27AE629F54EB29FF652)
2. 在项目列表中找到需要开通Device Security服务的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/cQ-Gvy7iTZq-KDiG8ouoSA/zh-cn_image_0000002838484155.png?HW-CC-KV=V1&HW-CC-Date=20261218T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=E17531316C6D99CEBC7E27438CC3DA65971588F4E268B6AF2ED89CF757EDCBF1)
3. 选择“开放能力管理”Tab页，找到需要使用的功能，点击左侧的按钮，开通相应的功能。

   * **应用设备状态检测**：勾选“应用设备状态检测”并点击“保存”，接入“应用设备状态检测”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/UxV5V4CVRoa0IW0BxUvbDg/zh-cn_image_0000002810364228.png?HW-CC-KV=V1&HW-CC-Date=20261218T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=9782970EE8A9D505737A14F34741853BEF197381CF0BACB1C1B685527FC99D3D)
   * **安全检测**：勾选“安全检测服务”并点击“保存”，接入“安全检测服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/gxPiw_JaSQChf8lV2mQ0Tg/zh-cn_image_0000002838524125.png?HW-CC-KV=V1&HW-CC-Date=20261218T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=04B444A0B61E2621C8641C1451697B242B28D710105EA87C22B4A0BB73C650CE)
   * **可信应用服务**：点击“可信应用服务”右侧申请按钮，接入“可信应用服务”，审核通过后勾选对应服务并点击“保存”该服务配置。

     ① 点击“可信应用服务”右侧申请按钮，接入“可信应用服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/1B7YbTKnQi6b-kiQCQWEIw/zh-cn_image_0000002810524224.png?HW-CC-KV=V1&HW-CC-Date=20261218T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=34DAC8C069B2A60F14BE10193393E079DC8F2B07611BF96D541B6523E4779E09)

     ② 参考“申请原因”中的模板，提供申请必需的相关信息，包含申请使用的服务、使用该服务的场景，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/7Qkq4pjERwuehpz6iSkwsg/zh-cn_image_0000002838484157.png?HW-CC-KV=V1&HW-CC-Date=20261218T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ACAAA4511D6B062F43E98A799CBE311F789EE35D499C61F0E64DC681DBEFB08)

     **说明** 

     提交申请后，HarmonyOS开发者中心将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
   * **业务风险检测-涉诈剧本检测**：点击“涉诈剧本检测”右侧申请按钮，接入“涉诈剧本检测”，审核通过后勾选对应服务并点击“保存”该服务配置。

     ① 在申请“涉诈剧本检测”前，需要在[华为开发者联盟](https://developer.huawei.com/consumer/cn/)网站上注册成为开发者，并完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。

     ② 点击“涉诈剧本检测”右侧申请按钮，接入“涉诈剧本检测”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/Oz9Iv3q0Rvq27fZf_-lBiQ/zh-cn_image_0000002810364230.png?HW-CC-KV=V1&HW-CC-Date=20261218T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=7820D57651AFE900DD8A1C55DD096C9660101A3106E6400F3DB30193095A9911)

     ③ 参考“申请原因”中的模板，提供申请必需的相关信息，包含Developer ID、公司名称、应用名称、申请使用的服务、使用该服务的场景，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/_DRNcnBtSmO2SmFq2pTPtA/zh-cn_image_0000002838524127.png?HW-CC-KV=V1&HW-CC-Date=20261218T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=27D060B781218621ED1BBD05627C8AD9EAC8A833203FCEA40F1E47BE13387ADB)

     **说明** 

     提交申请后，HarmonyOS开发者中心将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
   * **数字盾服务**：申请本服务前，需于[华为开发者联盟](https://developer.huawei.com/consumer/cn/)完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。认证通过后，您将在“开放能力管理”界面中查找到相应服务入口。

     ① 点击“数字盾服务”右侧申请按钮，接入“数字盾服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/6egxBqy3RUeCV0Q0uUT2iQ/zh-cn_image_0000002810524226.png?HW-CC-KV=V1&HW-CC-Date=20261218T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EEB8F5C1697BD27A43626997AB7903EE13574FC636E321AAB46B327F42E2EF2)

     **说明** 

     请您在申请框填写“数字盾服务”申请原因和应用场景。HarmonyOS开发者中心将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。

     ② 审核通过后勾选对应服务并点击“保存”该服务配置。
   * **星盾机密风控引擎**​：在申请“星盾机密风控引擎”前，需要在[华为开发者联盟](https://developer.huawei.com/consumer/cn/)网站上注册成为开发者，并完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。

     ① 点击“星盾机密风控引擎”右侧申请按钮，接入“星盾机密风控引擎”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/dRp4FqXBSoquNiODc2SG_g/zh-cn_image_0000002838484159.png?HW-CC-KV=V1&HW-CC-Date=20261218T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF7E5411AA6C9EEB4800662E771CFC1F732962718EA023FD377EDCE7B592E9B9)

     ② 参考“申请原因”中的模板，提供申请必需的相关信息，包含公司名称、应用用户规模、使用场景及用途，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/nJsLYmWgTQObxNlwIhN4xQ/zh-cn_image_0000002810364232.png?HW-CC-KV=V1&HW-CC-Date=20261218T232740Z&HW-CC-Expire=31536000000&HW-CC-Sign=58839A3CE3361329A5C7F502035F0BA34C4FE76907F7D4096458FAA96710259D)

     **说明** 

     提交申请后，HarmonyOS开发者中心将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
4. 申请Profile（.p7b）文件，具体操作请参见[申请调试Profile](../app/agc-help-debug-profile-0000002248181278.md)。

   **说明** 

   在开通服务后，需要重新申请Profile（.p7b）文件。
