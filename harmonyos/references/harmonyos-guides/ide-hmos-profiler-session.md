---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-session
title: 会话区
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > DevEco Profiler调优工具简介 > 会话区
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:06+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:40918c191c1d6384a9bc91ab261de93bcb4d345f005ff918cb5c276e915c5d9a
---

DevEco Profiler左侧为会话区，分为两个部分：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/0KPFPZa3TrGHMwwxOOoWSw/zh-cn_image_0000002798751172.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAD0A18D521FF6AFE4D30420DDC68D4B1B9795E2571AE3B5A373C7DE793D9B47 "单击放大")

① 调优目标选择区域：选择被调优的设备、应用包及应用进程作为后续调优会话的分析对象。

② 会话列表区域：记录当前已创建的调优分析会话，每一个会话都会包含：会话的名称、会话当前状态、会话对应的录制时长信息。单击列表中的会话后，界面右侧数据区将显示其数据内容。

**说明** 

会话录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/mnS_6d7iTqOXYNaaom9nOQ/zh-cn_image_0000002827191097.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF5F822DF6F1001F46A6FBBF210C2BF088FE1413FA3EA53F67914E2202832031)图标，表示数据处于解析状态，请耐心等待解析完成。

* **创建会话**：点击会话列表![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/XOXaW1UcTbeCs13BqWpJJQ/zh-cn_image_0000002827031143.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7DBA1827A5C11082C38E12268C1298F9929E7B1E8FA3DF0CEDA2BD22D4DFF2B)图标，在弹窗中选中任意模板，点击下方**新建会话**按钮，即可创建出一个全新的会话。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/Zf6CelD8Sl6Lwgbg9_Iebw/zh-cn_image_0000002827191103.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=B908E6A59B2CF628EC1706A92B182986D21F4B06839DAE810CB9DA119BA14B73 "单击放大")
* **数据导入**：单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/X3ELvZ9HSW-xj5uxZ_uDfg/zh-cn_image_0000002798751174.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=98B6593964A077CF6558604B6FFB7C6D266F3EA938D8326882AF123848265322)图标选择.insight文件，即可导入历史数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/uuGyPAsIQYuIGCVsz4svBw/zh-cn_image_0000002827191101.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC6137CE0A3B6D957090D4E36D66A8CA76865BE098E0683508D6A8A7156A71FE "单击放大")
* **数据导出**：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/f-cQai4MR12k7Fv02JPIXg/zh-cn_image_0000002827191099.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BA1E43277A66292B671FAEDB7E9F69746059B6E32667FAC051A1467C6A7DE3F "单击放大")，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。
