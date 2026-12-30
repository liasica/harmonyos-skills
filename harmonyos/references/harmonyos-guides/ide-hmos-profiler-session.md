---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-session
title: 会话区
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > DevEco Profiler调优工具简介 > 会话区
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:54+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:037b684176d444640a4c29327e15567436faefbb4d819547069089f18a581ac1
---

DevEco Profiler左侧为会话区，分为两个部分：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/RIcyv5H8SnqX6tPC7dKJ2w/zh-cn_image_0000002810327072.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=F82DCA189B7AAF6E9F1368A1E945D14B257CEC51DA6067D3959655B5198DF2F8 "单击放大")

① 调优目标选择区域：选择被调优的设备、应用包及应用进程作为后续调优会话的分析对象。

② 会话列表区域：记录当前已创建的调优分析会话，每一个会话都会包含：会话的名称、会话当前状态、会话对应的录制时长信息。单击列表中的会话后，界面右侧数据区将显示其数据内容。

**说明** 

会话录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/9PYykFQtRxW-IGAgk76iLg/zh-cn_image_0000002810167084.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=9869CCECA8FA10015CFB0F87BF2528161EBAA5F6DBB26D39958077D943F0CF56)图标，表示数据处于解析状态，请耐心等待解析完成。

* **创建会话**：点击会话列表![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/VBK5C26_TCOf07f7XVGRVA/zh-cn_image_0000002838367005.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=09FA97B885FC453DBCD62D3EA1DDB58B6F731962F61B427EF44FB54D717365DE)图标，在弹窗中选中任意模板，点击下方**新建会话**按钮，即可创建出一个全新的会话。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/COuXwO5BQQWGxwS66wuAVg/zh-cn_image_0000002838447019.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A97EFFF8EF384B7A2A05FB93544316E5360A8D7D8F30FCED41FE04BD895A986 "单击放大")
* **数据导入**：单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/V6N_tkwrT5q5yF0MTXaNMQ/zh-cn_image_0000002810327076.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F664F0B948A651610400100F47E3010347AB5E187D737FAB6E648BACD63DF94)图标选择.insight文件，即可导入历史数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/8jL5LYJTQQK_CLSNsnb0EQ/zh-cn_image_0000002810167086.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BCEFBFA4E94B8BEC8647C97FA4CAF4B73899F437046D072F16AE373EA2101BF "单击放大")
* **数据导出**：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/KfR8YlJLQXCiw9mFhvYq4Q/zh-cn_image_0000002838447017.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=17051AE5EAECDA670C34BAB9C799456D21C4F2EABB3417521F379AAD521C3E3C "单击放大")，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。
