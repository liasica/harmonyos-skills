---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-session
title: 会话区
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > DevEco Profiler调优工具简介 > 会话区
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:52+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:19d206b0f99f9ddd7bff4762c7a10386b3d9e0a119f5961414f9a12300a06078
---

DevEco Profiler左侧为会话区，可以分为三个部分。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/Ic0KmtnITxmuTmlUOiUXmw/zh-cn_image_0000002821823619.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EA3001EEE604F6BE6CF3D97095E7D0A0B3A24D7F400FD40136FA08A37608570 "单击放大")

① 调优目标选择区域。用于选择设备及要分析的应用和进程。

② 会话列表区域。

* 记录当前已创建的调优分析会话，默认显示实时监控（Realtime Monitor）任务，每个会话包含：会话名称（图例中的"Launch"）、当前状态（图例中的"Recorded"）、录制时长（图例中的"7s 605ms"）；单击列表中会话后，右侧数据区将显示具体的数据内容；会话支持拖拽方式调整顺序。
* 录制/删除会话：将鼠标悬停在图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/QP-gJhbuQlSO5nH_sZhlhg/zh-cn_image_0000002793023686.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D604E0B30C75629A26BB4D4DB86C931564F5DEFE353FE02A91A01D4454E2582)上，会话要观测的调优对象的基本信息会以Tooltip形式展示。点击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/p_EY4DPpS52gbVpieLG6WA/zh-cn_image_0000002821823625.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=379B7BE8692CCFEDE7C0C4C55C3116504C010022BE6F45E196C70455E95D54EC)/![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/BXO9a1FqSFC4WUwg5WtQeA/zh-cn_image_0000002793023676.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9185A880B0EE0AD3BC19426B2AF5888946C4D05AFC34F6825E2C5F71D04F5D3)按钮，开启/停止会话录制，开发者可以操作应用复现性能劣化场景；录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/yNXMD-dZQ0erEswe7NvtNQ/zh-cn_image_0000002793023684.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=6735259848A5F28DAB9CA7D458746B04308CCEE8F89F44B61E6C21915A09C186)图标，表示数据处于解析状态，请等待解析完成。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/nFSgsAduRbOXG9s0ex6dIQ/zh-cn_image_0000002793023692.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=C50A4EA4045D3A49F7D3B725293835CD5260C8C695907BB1C9594CC12A42870E)将删除该会话。

**说明** 

* 仅成功录制或导入的session可长期存留在任务列表中；录制失败或未启动录制的session，在设备/应用切换时自动从任务列表中清除。

* 数据导出：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/M7BUW88kR1irs_G1Fj9kPg/zh-cn_image_0000002792863718.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=F46B80353E9FB476635A90F255468941223760B249C6A3356397F50AB7F01B77)，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。
* 智慧调优：提供[智慧调优](ide-ai-profiler.md)功能![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/ML4D9dhmQ3KeS5d9dqya-w/zh-cn_image_0000002821823633.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE43652857E62934445353EA5BE067BA735AA87E9C828630C62F8C1B847E4FFE "单击放大")，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因，目前支持对Launch、Frame、Allocation、Snapshot模板进行智慧调优分析。
* 查看会话：会话区存在活跃会话和历史会话两种，活跃会话可直接看到，历史会话需要点击**View Successful Sessions**查看，两种会话总数量不超过15个。开发者主动选择新的调优目标后，相关会话进入历史会话。历史会话中支持删除会话和数据导出。

③ 场景化模板选择区域。

* 创建会话：DevEco Profiler提供[Frame](ide-insight-session-frame.md)、[Launch](ide-launch-overview.md)、[Snapshot](ide-insight-session-snapshot.md)、[Allocation](ide-insight-session-allocations.md)、[ArkUI](ide-arkui-analysis.md)、[ComMemory](ide-commemory.md)、[Energy](ide-profiler-energy.md)、[ArkWeb](ide-profiler-arkweb.md)、[Network](ide-profiler-network.md)、[Concurrency](ide-parallel-concurrency-analysis.md)、[GPU](ide-profiler-gpu.md)、[Time](ide-insight-session-time.md)、[CPU](ide-insight-session-cpu.md)、[FileSystem](ide-profiler-filesystem.md)等场景化分析模板，提供对不同性能问题场景的数据分析方案，选中任意模板图标，点击下方**Create Session**按钮，即可创建出一个全新的会话。
* 数据导入：在③场景化模板选择区域，点击**Open File**按钮，即可选择数据进行导入。当前支持导入.insight，.htrace， .ftrace，.heapsnapshot，.rawheap, .sys，.perfdata，.data，.nas（包含Native Allocation数据的文件），.txt（包含Native Allocation数据的文件），.acm文件，.zip（包含.htrace、.rawheap和.binpb文件，或只包含.htrace文件）。从26.0.1版本开始支持导入.zip文件。

* 配置Profiler缓存路径：在③场景化模板选择区域，点击左上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/9w0srmZKSg2QbOIubM79TQ/zh-cn_image_0000002792863726.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=440F8200EA666F96288D509E324C00EA1638B7E899CD3B67A2C1CB6E3F02F56B "单击放大")设置按钮，设置Profiler缓存文件的保存路径。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/mvuCKQnTTHqD1HPTBwTZiw/zh-cn_image_0000002821743621.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=6504B66EF11D6649E881CF7FBC86CAF5D06209A3F7D0EDB8CDA45DA4A6025A80)
