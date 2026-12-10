---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-profiler-session
title: 会话区
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > DevEco Profiler调优工具简介 > 会话区
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:07+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:7d45a6fbbaaa2ea3a6993871f9cd7a829acad4b4af8e258b229a5ad35e17c656
---

DevEco Profiler左侧为会话区，分为两个部分：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/ixxg4LCWTgCmQmEwG06O4w/zh-cn_image_0000002798751172.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=C88BD2A2F0CFF1D824E7576FD9436D8AB82EB502C85E0E3A7761409C1677FCE4 "单击放大")

① 调优目标选择区域：选择被调优的设备、应用包及应用进程作为后续调优会话的分析对象。

② 会话列表区域：记录当前已创建的调优分析会话，每一个会话都会包含：会话的名称、会话当前状态、会话对应的录制时长信息。单击列表中的会话后，界面右侧数据区将显示其数据内容。

**说明** 

会话录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/52LiW3r4TJ6zc5ufNdl3Mw/zh-cn_image_0000002827191097.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9E81A8284E108F58E36ED420AF5812E7DAF36959857364EEB725F1B5EE2ACB5)图标，表示数据处于解析状态，请耐心等待解析完成。

* **创建会话**：点击会话列表![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/MdYhnKSzQNuTKjIxdyEI5w/zh-cn_image_0000002827031143.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=2198BC9B3AC0B4CE9D964217994C20CFA60CEBE19254376C250C5CDA5521993C)图标，在弹窗中选中任意模板，点击下方**新建会话**按钮，即可创建出一个全新的会话。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/up17SczAS5OQFqR4bNjtJw/zh-cn_image_0000002827191103.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F2FADA53071FA3C2760136231019A2931DD37876C57DA8E255F39F706032EF4 "单击放大")
* **数据导入**：单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/loVSfDVhQA22xgoHLylThg/zh-cn_image_0000002798751174.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=65D3D0B0E9A8405F5A5360119519E48FB70A1D9162FE14A7BC8C13872E953947)图标选择.insight文件，即可导入历史数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/q1K17HRzRCKf4TZ2NjIRXQ/zh-cn_image_0000002827191101.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A4170CAACA69E85FE635594874E1B29F2585F5B0C0B04012BD5C77E5E5BD5FF "单击放大")
* **数据导出**：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/FYJg_n0EQxakPiVIVIOehQ/zh-cn_image_0000002827191099.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1B45FA8A16F90789828D75E7B417011AA8FF5B15386740372FB459CF2D8A31D "单击放大")，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。
