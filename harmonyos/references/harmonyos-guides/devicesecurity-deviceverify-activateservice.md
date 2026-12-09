---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/devicesecurity-deviceverify-activateservice
title: 开通Device Security服务
breadcrumb: 指南 > 系统 > 安全 > Device Security Kit（设备安全服务） > 开发准备 > 开通Device Security服务
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:54+08:00
doc_updated_at: 2026-11-18
content_hash: sha256:c2653fc3698e768624b7b93af3db72acc103d495e798407f940bde8d7e1a3c14
---

在开通Device Security服务前，请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作，再继续进行以下开发活动。

**说明** 

Device Security包括应用设备状态检测、安全检测、可信应用服务、业务风险检测、数字盾服务，开发者请根据实际使用场景，选择开启某个或者多个能力开关。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择开发与服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/ZNv-wnlgSxqfjiW-1Lv0EQ/zh-cn_image_0000002801147470.png?HW-CC-KV=V1&HW-CC-Date=20261209T043753Z&HW-CC-Expire=31536000000&HW-CC-Sign=82405BD9EDF18B8473A5D1C364C0D7F4A1FFF03D8E1FA34480B543EBDFD7B8FD)
2. 在项目列表中找到需要开通Device Security服务的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/v6rmzyVeTk-lg5lNW0bTGg/zh-cn_image_0000002829707329.png?HW-CC-KV=V1&HW-CC-Date=20261209T043753Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF0EAA87FE697015661FDA30A9F394B42081721ED3981BAB73F0A6FAD8C0A19B)
3. 选择“开放能力管理”Tab页，找到需要使用的功能，点击左侧的按钮，开通相应的功能。

   * **应用设备状态检测**：勾选“应用设备状态检测”并点击“保存”，接入“应用设备状态检测”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/z-9HhGnFRM6ns3MF7-o7lA/zh-cn_image_0000002829747269.png?HW-CC-KV=V1&HW-CC-Date=20261209T043753Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CC481504A7D709701349C9078CD70A2651461841BA447B875FC219221546894)
   * **安全检测**：勾选“安全检测服务”并点击“保存”，接入“安全检测服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/L_9S5ZheRzytvMrDfm0LwA/zh-cn_image_0000002801307420.png?HW-CC-KV=V1&HW-CC-Date=20261209T043753Z&HW-CC-Expire=31536000000&HW-CC-Sign=61BD362DADF5AE0B069DDA579D81DB701FECC94426D361F5340E1266538755EF)
   * **可信应用服务**：勾选“可信应用服务”并点击“保存”，接入“可信应用服务”。

     **说明** 

     开通“可信应用服务”需要先申请进入允许清单，请将Developer ID、公司名称、应用名称、申请使用的服务和使用该服务的场景，发送到agconnect@huawei.com。AGC运营将审核相关材料，通过后将为您配置受限开放服务使用的名单，审核周期为1-3个工作日，请耐心等待。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/wnbtNyX-SHy4MVf-DFN_ZA/zh-cn_image_0000002801147472.png?HW-CC-KV=V1&HW-CC-Date=20261209T043753Z&HW-CC-Expire=31536000000&HW-CC-Sign=4549CDAFFAD7D7A1EDFC9DE8054D7427EF63F7ED61C1525BD77389D975808796)
   * **业务风险检测-涉诈剧本检测**：点击“涉诈剧本检测”右侧申请按钮，接入“涉诈剧本检测”，审核通过后勾选对应服务并点击“保存”该服务配置。

     ① 在申请“涉诈剧本检测”前，需要在[华为开发者联盟](https://developer.huawei.com/consumer/cn/)网站上注册成为开发者，并完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。

     ② 点击“涉诈剧本检测”右侧申请按钮，接入“涉诈剧本检测”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/pt2r84oOQjS_zwKLPKQOZg/zh-cn_image_0000002829707331.png?HW-CC-KV=V1&HW-CC-Date=20261209T043753Z&HW-CC-Expire=31536000000&HW-CC-Sign=A26D4F6749190631A5FEFAFF50FADFEAC6C2C4B5574F8EBB335AFE3387B12167)

     ③ 参考“申请原因”中的模板，提供申请必需的相关信息，包含Developer ID、公司名称、应用名称、申请使用的服务、使用该服务的场景，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/ieHZz6dfQv--ojBqKFdtYA/zh-cn_image_0000002829747271.png?HW-CC-KV=V1&HW-CC-Date=20261209T043753Z&HW-CC-Expire=31536000000&HW-CC-Sign=734D832641DE84A1500242D204F9CEC176CD5D3AB1D7A24314A992EC2C47DB55)

     **说明** 

     提交申请后，AGC运营将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
   * **数字盾服务**：申请本服务前，需于[华为开发者联盟](https://developer.huawei.com/consumer/cn/)完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。认证通过后，您将在“开放能力管理”界面中查找到相应服务入口。

     ① 点击“数字盾服务”右侧申请按钮，接入“数字盾服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/FFAvUNFKTOe4aqQadIkLsg/zh-cn_image_0000002801307422.png?HW-CC-KV=V1&HW-CC-Date=20261209T043753Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D934579A5C8783D634273FF270035FD2014FA974F253F6FC67F6EC5B217BDCA)

     **说明** 

     请您在申请框填写“数字盾服务”申请原因和应用场景。AGC运营将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。

     ② 审核通过后勾选对应服务并点击“保存”该服务配置。
   * **星盾机密风控引擎**​：在申请“星盾机密风控引擎”前，需要在[华为开发者联盟](https://developer.huawei.com/consumer/cn/)网站上注册成为开发者，并完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。

     ① 点击“星盾机密风控引擎”右侧申请按钮，接入“星盾机密风控引擎”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/P7lXKppeSia5aXHSBICNzw/zh-cn_image_0000002801147474.png?HW-CC-KV=V1&HW-CC-Date=20261209T043753Z&HW-CC-Expire=31536000000&HW-CC-Sign=42CDAAFE76BFCC52E5D639207829CD663E300345F5D6EACAD2C7D66F2E014821)

     ② 参考“申请原因”中的模板，提供申请必需的相关信息，包含公司名称、应用用户规模、使用场景及用途，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/HJDvmMnpTFybQ-Ipus9yxw/zh-cn_image_0000002829707333.png?HW-CC-KV=V1&HW-CC-Date=20261209T043753Z&HW-CC-Expire=31536000000&HW-CC-Sign=B251AA37426B56FB7DB6D77ABFF20ECE5B6425BA6599944C60553A05F844AF76)

     **说明** 

     提交申请后，AGC运营将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
4. 申请Profile（.p7b）文件，具体操作请参见[申请调试Profile](../app/agc-help-debug-profile-0000002248181278.md)。

   **说明** 

   在开通服务后，需要重新申请Profile（.p7b）文件。
