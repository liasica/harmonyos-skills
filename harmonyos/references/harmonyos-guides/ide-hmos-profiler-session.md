---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-session
title: 会话区
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > DevEco Profiler调优工具简介 > 会话区
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:49+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:d37ed3e9b5d6c74800b0ab9cd34469cacebeac9ba1587bd4ccd6545889c2e4de
---

DevEco Profiler左侧为会话区，分为两个部分：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/utFOKM8SQGCkhnhcS7aekg/zh-cn_image_0000002810327072.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC06BF0D35B67A2B9B81C59C9424D36A000744E261FC1C9C3C11AB25B16E0161 "单击放大")

① 调优目标选择区域：选择被调优的设备、应用包及应用进程作为后续调优会话的分析对象。

② 会话列表区域：记录当前已创建的调优分析会话，每一个会话都会包含：会话的名称、会话当前状态、会话对应的录制时长信息。单击列表中的会话后，界面右侧数据区将显示其数据内容。

**说明** 

会话录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/zSDC7SSORzWJRoGS2lZbTg/zh-cn_image_0000002810167084.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=67EC2FAC91E043E99F2DC3A7E6DF9979FB3B16985D2CA7272934365A3E6FC726)图标，表示数据处于解析状态，请耐心等待解析完成。

* **创建会话**：点击会话列表![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/8qAP-5x4R86_XR3H13RxFg/zh-cn_image_0000002838367005.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F911A4F4AD08B9EA742A6EBD98F4C6605C3DB5FEAAD62DBB709A7089C268473)图标，在弹窗中选中任意模板，点击下方**新建会话**按钮，即可创建出一个全新的会话。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/IKPBltVgRI6XwW559uFAOg/zh-cn_image_0000002838447019.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A7487BB530BF96DFD4C3FC2A3DD4AFABE5C1D2C2862B5138D51FA30923BC2D3 "单击放大")
* **数据导入**：单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/48-yh0wXS2K4SOuqnd6BLQ/zh-cn_image_0000002810327076.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EA1DBEDBC0BD1D3AFE652616BB96AD50DA8AD7603D54B7F43F7CF8BEBF6A7D0)图标选择.insight文件，即可导入历史数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/RI0bFfxVQfGagdkh8uKNVA/zh-cn_image_0000002810167086.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=00E79C7C7844C259FEC5FB211A9FEE5563F0BBF7B50647C9CC8F49C650EF7EF6 "单击放大")
* **数据导出**：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/9mwMDfs-QpeyeGSycJoSFg/zh-cn_image_0000002838447017.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=43F3020BDE613181F913FAAC73B38CB6022B0B9A1E31E3D473FE37E3DB9D9AE0 "单击放大")，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。
