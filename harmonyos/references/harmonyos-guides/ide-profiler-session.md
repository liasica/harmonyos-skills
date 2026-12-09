---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-session
title: 会话区
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > DevEco Profiler调优工具简介 > 会话区
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:23+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:ed8b0b83ab3350f9dba35e8f857c79ecafd4792f935b3ed7eed459c6fb59994c
---

DevEco Profiler左侧为会话区，可以分为三个部分。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/UPh0fdUURGCCJoSRJ-FMaA/zh-cn_image_0000002821823619.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=095CB1B106F5532C1A676AEC9D85FFF32F3B589931A1ADA4CD0037214B86A66B "单击放大")

① 调优目标选择区域。用于选择设备及要分析的应用和进程。

② 会话列表区域。

* 记录当前已创建的调优分析会话，默认显示实时监控（Realtime Monitor）任务，每个会话包含：会话名称（图例中的"Launch"）、当前状态（图例中的"Recorded"）、录制时长（图例中的"7s 605ms"）；单击列表中会话后，右侧数据区将显示具体的数据内容；会话支持拖拽方式调整顺序。
* 录制/删除会话：将鼠标悬停在图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/5juKIa6gRtKeCbg7nMVpkA/zh-cn_image_0000002793023686.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2814593C161EE97276D53CCC618F9CF3BBC8889DD2889E75C9892285E64A22E)上，会话要观测的调优对象的基本信息会以Tooltip形式展示。点击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/PJlgyQt-TbSy9a_r3ndnpQ/zh-cn_image_0000002821823625.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=B939ABE098B5D803C97B0329D3C896010CBB4724BFFDB3E54F5AF4AED8AEFFD1)/![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/Bmtp7vDjTp6knQeZJo1eZg/zh-cn_image_0000002793023676.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BD5225F74366E6C74DC631A8D6D55EA8A8BB3373AA84127B9F8DFF8AEB01293)按钮，开启/停止会话录制，开发者可以操作应用复现性能劣化场景；录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/A8H54ZVbRp-ndDh8N7HvYw/zh-cn_image_0000002793023684.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF3D7D1047CED3D31E021667BEC91C9024E1F85907571142A773DADA14B5573A)图标，表示数据处于解析状态，请等待解析完成。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/PI0UjYs8Rca8GYdSg3MzlQ/zh-cn_image_0000002793023692.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=08EE5A71AB5CF2C722B65A2A33A23CD84020C8B13AE32748A9217ABE84096EFA)将删除该会话。

**说明** 

* 仅成功录制或导入的session可长期存留在任务列表中；录制失败或未启动录制的session，在设备/应用切换时自动从任务列表中清除。

* 数据导出：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/zB6EtGU6TL-GmmnBEviDCg/zh-cn_image_0000002792863718.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=10E0FC7DA0D092E64E2194F9E6A972F0CD1B7598D410BC99AB0DD3AE533283D8)，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。
* 智慧调优：提供[智慧调优](ide-ai-profiler.md)功能![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/P5R2wfelSme-65Sl--HScQ/zh-cn_image_0000002821823633.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=30256519830184F6DE75EA6611639BB2E74CF9998AF79134D75147AB11A87782 "单击放大")，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因，目前支持对Launch、Frame、Allocation、Snapshot模板进行智慧调优分析。
* 查看会话：会话区存在活跃会话和历史会话两种，活跃会话可直接看到，历史会话需要点击**View Successful Sessions**查看，两种会话总数量不超过15个。开发者主动选择新的调优目标后，相关会话进入历史会话。历史会话中支持删除会话和数据导出。

③ 场景化模板选择区域。

* 创建会话：DevEco Profiler提供[Frame](ide-insight-session-frame.md)、[Launch](ide-launch-overview.md)、[Snapshot](ide-insight-session-snapshot.md)、[Allocation](ide-insight-session-allocations.md)、[ArkUI](ide-arkui-analysis.md)、[ComMemory](ide-commemory.md)、[Energy](ide-profiler-energy.md)、[ArkWeb](ide-profiler-arkweb.md)、[Network](ide-profiler-network.md)、[Concurrency](ide-parallel-concurrency-analysis.md)、[GPU](ide-profiler-gpu.md)、[Time](ide-insight-session-time.md)、[CPU](ide-insight-session-cpu.md)、[FileSystem](ide-profiler-filesystem.md)等场景化分析模板，提供对不同性能问题场景的数据分析方案，选中任意模板图标，点击下方**Create Session**按钮，即可创建出一个全新的会话。
* 数据导入：在③场景化模板选择区域，点击**Open File**按钮，即可选择数据进行导入。当前支持导入.insight，.htrace， .ftrace，.heapsnapshot，.rawheap, .sys，.perfdata，.data，.nas（包含Native Allocation数据的文件），.txt（包含Native Allocation数据的文件），.acm文件，.zip（包含.htrace、.rawheap和.binpb文件，或只包含.htrace文件）。从26.0.1版本开始支持导入.zip文件。

* 配置Profiler缓存路径：在③场景化模板选择区域，点击左上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/txOEcGslTZuVj_2q43cFaA/zh-cn_image_0000002792863726.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF7365FC770F55C3EF62EFE38EC77FC07CDF780170B04A8AEB2ABCD8B2574D97 "单击放大")设置按钮，设置Profiler缓存文件的保存路径。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/_CW_jtEuSaia3DehK3wlfg/zh-cn_image_0000002821743621.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=526373558AFC1E974D5BB9B7698AE6D2FB0D0B7FF7BCDFBE8662193D32F84A8B)
