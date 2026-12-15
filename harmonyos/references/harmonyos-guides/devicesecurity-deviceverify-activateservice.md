---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/devicesecurity-deviceverify-activateservice
title: 开通Device Security服务
breadcrumb: 指南 > 系统 > 安全 > Device Security Kit（设备安全服务） > 开发准备 > 开通Device Security服务
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:24+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:9ea4dd421b48de9c4b7d76987d308929b5b45c144d6567ecdd3aa3f0a77d1c65
---

在开通Device Security服务前，请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作，再继续进行以下开发活动。

**说明** 

Device Security包括应用设备状态检测、安全检测、可信应用服务、业务风险检测、数字盾服务，开发者请根据实际使用场景，选择开启某个或者多个能力开关。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择开发与服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/PfKGDflZRMq-k9udKt7hwQ/zh-cn_image_0000002834465433.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=11A7299938172D277EAC25D57F7F20EACB9E915CC750F6B2C9777588D6D31113)
2. 在项目列表中找到需要开通Device Security服务的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/8UlT79FtTsC8w9VuCor7SA/zh-cn_image_0000002806145684.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D164AD0E46A93F9579573847BA49C2A78808AF3A6B6E41B1F31A3E1AEA62BB0)
3. 选择“开放能力管理”Tab页，找到需要使用的功能，点击左侧的按钮，开通相应的功能。

   * **应用设备状态检测**：勾选“应用设备状态检测”并点击“保存”，接入“应用设备状态检测”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/VmDHPqldR0KXoINiSJdLOA/zh-cn_image_0000002834385441.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB7FA569FAE7E9234D4C2127B090AA6B2B127E12257BA6668EC3387CA1B1B952)
   * **安全检测**：勾选“安全检测服务”并点击“保存”，接入“安全检测服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/ehRV-KhkQIyTZTXfRJDK9A/zh-cn_image_0000002805985752.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=326EAA2A8774FCE83214E9A07F17ECEF10AB7BAB475FC5689744502AC6BE6E2F)
   * **可信应用服务**：点击“可信应用服务”右侧申请按钮，接入“可信应用服务”，审核通过后勾选对应服务并点击“保存”该服务配置。

     ① 点击“可信应用服务”右侧申请按钮，接入“可信应用服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/jpxB0zhMTYiHd1KnHRMGEQ/zh-cn_image_0000002834465435.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1CD88735863DB439510E487AE92538D9CF90369ED567C391DDCC57F61B201D7)

     ② 参考“申请原因”中的模板，提供申请必需的相关信息，包含申请使用的服务、使用该服务的场景，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/QRYEQj3mRJyB7HOyMnpNmw/zh-cn_image_0000002806145686.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DBA3E227F97DEA9BD42AFBEEE1A4AB6F49908BC3A585AE3CD4897B01388DC40)

     **说明** 

     提交申请后，AGC运营将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
   * **业务风险检测-涉诈剧本检测**：点击“涉诈剧本检测”右侧申请按钮，接入“涉诈剧本检测”，审核通过后勾选对应服务并点击“保存”该服务配置。

     ① 在申请“涉诈剧本检测”前，需要在[华为开发者联盟](https://developer.huawei.com/consumer/cn/)网站上注册成为开发者，并完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。

     ② 点击“涉诈剧本检测”右侧申请按钮，接入“涉诈剧本检测”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/19AfmlPRQ-OnCBb9Nf6Jtg/zh-cn_image_0000002834385443.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DC6D931F883A9ECEE9D2FC07432B90626D19ACC37BD5BE37D0E9A5C6483C02F)

     ③ 参考“申请原因”中的模板，提供申请必需的相关信息，包含Developer ID、公司名称、应用名称、申请使用的服务、使用该服务的场景，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/eNWL18vAROSelwIKGBX69A/zh-cn_image_0000002805985754.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAC034FFEBBE75FC242B2BB2ED3466DD3FFF9ED9825C50F0737B4A6EA6E7F2BA)

     **说明** 

     提交申请后，AGC运营将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
   * **数字盾服务**：申请本服务前，需于[华为开发者联盟](https://developer.huawei.com/consumer/cn/)完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。认证通过后，您将在“开放能力管理”界面中查找到相应服务入口。

     ① 点击“数字盾服务”右侧申请按钮，接入“数字盾服务”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/IUrX3hqcSoe4o-z3sa7bjQ/zh-cn_image_0000002834465437.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDDAFD37B4DC97F4DC067362656811FD11F61BD251087B98B7CC8384B3363403)

     **说明** 

     请您在申请框填写“数字盾服务”申请原因和应用场景。AGC运营将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。

     ② 审核通过后勾选对应服务并点击“保存”该服务配置。
   * **星盾机密风控引擎**​：在申请“星盾机密风控引擎”前，需要在[华为开发者联盟](https://developer.huawei.com/consumer/cn/)网站上注册成为开发者，并完成[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)。

     ① 点击“星盾机密风控引擎”右侧申请按钮，接入“星盾机密风控引擎”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/qPjk_wJBRbO8QNMS0QAA8w/zh-cn_image_0000002806145688.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABE8356515BB04DCC6DE8B88BC6E951A152491AF7CD5FF029335A49AF38C2EBD)

     ② 参考“申请原因”中的模板，提供申请必需的相关信息，包含公司名称、应用用户规模、使用场景及用途，然后点击“提交”按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/HfanMxQ_SJ60zevuPTiR5w/zh-cn_image_0000002834385445.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=85F1BC2AAF668B04AF4B2D556F958201EFA389089FE8A427AC2285C6E1522F16)

     **说明** 

     提交申请后，AGC运营将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。该能力暂不支持In-house应用。
4. 申请Profile（.p7b）文件，具体操作请参见[申请调试Profile](../app/agc-help-debug-profile-0000002248181278.md)。

   **说明** 

   在开通服务后，需要重新申请Profile（.p7b）文件。
