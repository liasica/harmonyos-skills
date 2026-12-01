---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-session
title: 会话区
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > DevEco Profiler调优工具简介 > 会话区
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:39+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:805090141bdcf7d80d542e6eaf9c645c2a3d5fd433cc87ffb6aece3817ac0d94
---

DevEco Profiler左侧为会话区，分为两个部分：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/B9mr6BVYSoaNr5ABIYjwuQ/zh-cn_image_0000002820680955.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DF6D94D2D16BB35E2F468B7AAF8BD40E8E3C827689902D0A1CAFFC384CBCC4D "点击放大")

① 调优目标选择区域：选择被调优的设备、应用包及应用进程作为后续调优会话的分析对象。

② 会话列表区域：记录当前已创建的调优分析会话，每一个会话都会包含：会话的名称、会话当前状态、会话对应的录制时长信息。单击列表中的会话后，界面右侧数据区将显示其数据内容。

**说明** 

会话录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/EzJ2CQ1JSyuSd-4lIVfv6g/zh-cn_image_0000002820720959.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=435C43721DE30DFCCFDA2E3D05FDB707631DE8ABBD993DF52BFB33C9DF33AED3)图标，表示数据处于解析状态，请耐心等待解析完成。

* **创建会话**：点击会话列表![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/RBz_lUh7QGC-QCbVh6IpNA/zh-cn_image_0000002791841022.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5102B88B274DC4D4C0D4B732898DF0EF483B17C79D9011850BCDC8500232172)图标，在弹窗中选中任意模板，点击下方**新建会话**按钮，即可创建出一个全新的会话。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/tX_spJ5kRT2MPvnBCfQl7Q/zh-cn_image_0000002820720957.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=645863F67D4C166A6F43B3EB844405A7EBC6B0EE508EBFAAB10393CEC5556962 "点击放大")
* **数据导入**：单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/rEFQ-P7TR9iI-vNCJ3ek-Q/zh-cn_image_0000002792000996.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D6D0A4269BA7496FE5C0BEBC882BE6423585AD1588223BB44D37BE2429E971E)图标选择.insight文件，即可导入历史数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/zR968sazQ8iM5dAic4H4Dg/zh-cn_image_0000002820720961.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=88483CDCB2702F0929EBA6E87AC694F8915B381D09489B6535D43F39EB0B5BBA "点击放大")
* **数据导出**：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/OVE9pigPRJSHCG6e9aK9HA/zh-cn_image_0000002792000992.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=06391BE13FE19D1D96BA39E599EAEC37AFF0A17DA74E7396BAF9CDC64AAFF72C "点击放大")，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。
