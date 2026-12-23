---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-session
title: 会话区
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > DevEco Profiler调优工具简介 > 会话区
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:59+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:1423b42219203e95dadb038982ff9221ccd38dd0fec796a2f94edc128e0696b9
---

DevEco Profiler左侧为会话区，分为两个部分：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/fH0xKGz9THmwp_qn9aFcKQ/zh-cn_image_0000002810327072.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=12C83F4B8EBB8A24F8C60F221DBD5B322B86E482390E75BFE2A4AEC21FCA7561 "单击放大")

① 调优目标选择区域：选择被调优的设备、应用包及应用进程作为后续调优会话的分析对象。

② 会话列表区域：记录当前已创建的调优分析会话，每一个会话都会包含：会话的名称、会话当前状态、会话对应的录制时长信息。单击列表中的会话后，界面右侧数据区将显示其数据内容。

**说明** 

会话录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/lohHawNeSYqVFxIfW7G9jQ/zh-cn_image_0000002810167084.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=0652FCDBF2A909A0D40B6DE3B1E944952242D2837176056CBEB6E00C37E5BA7E)图标，表示数据处于解析状态，请耐心等待解析完成。

* **创建会话**：点击会话列表![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/AoJ2K5sBSqeUcoddjmn0fg/zh-cn_image_0000002838367005.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=86A9573D7C8D2D258FCA7F22245B24E047AE307C5B16F54FACD242FAA5323C97)图标，在弹窗中选中任意模板，点击下方**新建会话**按钮，即可创建出一个全新的会话。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/mkxuxuKMRJe9P0C8rZThag/zh-cn_image_0000002838447019.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=B32212E1D1491952DDB76DEA2670FE361D6041E87C98D47BDD5DE0DAF6B2B600 "单击放大")
* **数据导入**：单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/wePyA0tpRR2bBhqfuEn4Ig/zh-cn_image_0000002810327076.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=85C46704AEFF021F7126B60D7212F64F09F920B9071ADC1865A10D27C73423D4)图标选择.insight文件，即可导入历史数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/9gPoR07rSK-XMVP5RBOzvw/zh-cn_image_0000002810167086.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=85322D041A7E4CC3A6C3EF45F2126F6897B1B1328CB2CB200DDB7F9390FD7CD5 "单击放大")
* **数据导出**：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/msOBaYhuRTmZ1POBNDpr_g/zh-cn_image_0000002838447017.png?HW-CC-KV=V1&HW-CC-Date=20261223T001559Z&HW-CC-Expire=31536000000&HW-CC-Sign=254ED071053E5A02E38E04EF28460EDA9C66A897675A69ACA43ABE168BFC0D06 "单击放大")，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。
