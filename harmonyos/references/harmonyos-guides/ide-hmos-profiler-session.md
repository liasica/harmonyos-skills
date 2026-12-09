---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-session
title: 会话区
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > DevEco Profiler调优工具简介 > 会话区
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:38+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:f4cb8cd62eab416b2508b7a7c028bd12b93f18ed58f0a1b1042ca765b3b512ab
---

DevEco Profiler左侧为会话区，分为两个部分：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/iyv97oFHRSKGQPmtVSiKIg/zh-cn_image_0000002798751172.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B37DAEF747AC75BF7C8EB3B20F377866993BC8430EE29A5A5D14891EA6212DE "单击放大")

① 调优目标选择区域：选择被调优的设备、应用包及应用进程作为后续调优会话的分析对象。

② 会话列表区域：记录当前已创建的调优分析会话，每一个会话都会包含：会话的名称、会话当前状态、会话对应的录制时长信息。单击列表中的会话后，界面右侧数据区将显示其数据内容。

**说明** 

会话录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/zV49ZrlGTcWccsv58XEF9Q/zh-cn_image_0000002827191097.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=C26A76344818478E01E9A062AFB670E023585E11B5A041ED4ACFC8658BF745AE)图标，表示数据处于解析状态，请耐心等待解析完成。

* **创建会话**：点击会话列表![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/9wqxiehHSTKcRU_mh7zndQ/zh-cn_image_0000002827031143.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2C727D8B23C6FE1D3BCAE16644753969D3B364C1FCB1ED4017C856F34D6A20C)图标，在弹窗中选中任意模板，点击下方**新建会话**按钮，即可创建出一个全新的会话。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/73YAhY4zRQ6S6xvb_R53xw/zh-cn_image_0000002827191103.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C38FF243017CDD9BDE51879B01C30E0BB4926F84A4126512161C3818CFD39C1 "单击放大")
* **数据导入**：单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/I1p_c9tCSuq5SagcDF1jEg/zh-cn_image_0000002798751174.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=F474BBBC47EDD2112971B5AC524C36F0880BBF1A45BBD469580822C2ED232A81)图标选择.insight文件，即可导入历史数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/OOYTKitNS2e2PGOk4xxQCw/zh-cn_image_0000002827191101.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BE5D65A3999D74CAAF1679D9FB0757E7B0D93F7C153D225DAA23051BD6D14E8 "单击放大")
* **数据导出**：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/ptAGuEOAReig8qq3ZDQ-GQ/zh-cn_image_0000002827191099.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=F139F8CA8BA5B96DF273C7232604B71088D7856E43F387FBC0684EEC44681C0C "单击放大")，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。
