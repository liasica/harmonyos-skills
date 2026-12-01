---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-session
title: 会话区
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > DevEco Profiler调优工具简介 > 会话区
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:24+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:c8ad7b05309637c1d1bf21e8e18dc64b8d0f8b000da588c5f646c9141de2caa3
---

DevEco Profiler左侧为会话区，可以分为三个部分。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/fEtKyEn2TOyB1a5n7IPiTg/zh-cn_image_0000002821823619.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1D94465485E6C1EBD016A6173EE03417D1287C5141B74C82005A6B4FA97C0A5 "点击放大")

① 调优目标选择区域。用于选择设备及要分析的应用和进程。

② 会话列表区域。

* 记录当前已创建的调优分析会话，默认显示实时监控（Realtime Monitor）任务，每个会话包含：会话名称（图例中的"Launch"）、当前状态（图例中的"Recorded"）、录制时长（图例中的"7s 605ms"）；单击列表中会话后，右侧数据区将显示具体的数据内容；会话支持拖拽方式调整顺序。
* 录制/删除会话：将鼠标悬停在图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/lpSB0z8sRcC_-mgpRzR0tw/zh-cn_image_0000002793023686.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBA431CC27E61CA6B8CE6BF27E94B10FDAD63CC2DE52B543AA43E6E6FBD410E4)上，会话要观测的调优对象的基本信息会以Tooltip形式展示。点击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/F8x7Gs_MQPuWC12yzq_bKw/zh-cn_image_0000002821823625.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=D92133B1692129CBB86D9BCF383E27FC9368D8C9ABCBD022AAA881818D5D25CD)/![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/ZYFWs4MbT8ifpMU96Elr4A/zh-cn_image_0000002793023676.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C466804A1776060A8D0321E6352687A952DF60002B888A8E522197E5F94FA51)按钮，开启/停止会话录制，开发者可以操作应用复现性能劣化场景；录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/xuxL6r6GTFGDs_CvtQUylw/zh-cn_image_0000002793023684.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D2CC9B9476A6F1DC7D166AF6D9CA5CE392FE280CE78A140495139E7F68852C3)图标，表示数据处于解析状态，请等待解析完成。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/s9KnqkUGTRWf68Z9jkMMCg/zh-cn_image_0000002793023692.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=E51B59D964F0DA1BBAAB94CE92461376406E0181056BE70965F57AC2F7C4FD49)将删除该会话。

**说明** 

* 仅成功录制或导入的session可长期存留在任务列表中；录制失败或未启动录制的session，在设备/应用切换时自动从任务列表中清除。

* 数据导出：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/tpI633sWSqeybvP8TivT0w/zh-cn_image_0000002792863718.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=691638C61A4BFCF5044733504C2D615925FE27AA08C33E5963E0B54268A4EDA3)，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。
* 智慧调优：提供[智慧调优](ide-ai-profiler.md)功能![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/xHvmRnlPR9KdrRdNDhIVtQ/zh-cn_image_0000002821823633.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=16411ED12E8F3B13B9B567CAD50D43C75E308BF1AF6E6B47D5295A894E9014B6 "点击放大")，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因，目前支持对Launch、Frame、Allocation、Snapshot模板进行智慧调优分析。
* 查看会话：会话区存在活跃会话和历史会话两种，活跃会话可直接看到，历史会话需要点击**View Successful Sessions**查看，两种会话总数量不超过15个。开发者主动选择新的调优目标后，相关会话进入历史会话。历史会话中支持删除会话和数据导出。

③ 场景化模板选择区域。

* 创建会话：DevEco Profiler提供[Frame](ide-insight-session-frame.md)、[Launch](ide-launch-overview.md)、[Snapshot](ide-insight-session-snapshot.md)、[Allocation](ide-insight-session-allocations.md)、[ArkUI](ide-arkui-analysis.md)、[ComMemory](ide-commemory.md)、[Energy](ide-profiler-energy.md)、[ArkWeb](ide-profiler-arkweb.md)、[Network](ide-profiler-network.md)、[Concurrency](ide-parallel-concurrency-analysis.md)、[GPU](ide-profiler-gpu.md)、[Time](ide-insight-session-time.md)、[CPU](ide-insight-session-cpu.md)、[FileSystem](ide-profiler-filesystem.md)等场景化分析模板，提供对不同性能问题场景的数据分析方案，选中任意模板图标，点击下方**Create Session**按钮，即可创建出一个全新的会话。
* 数据导入：在③场景化模板选择区域，点击**Open File**按钮，即可选择数据进行导入。当前支持导入.insight，.htrace， .ftrace，.heapsnapshot，.rawheap, .sys，.perfdata，.data，.nas（包含Native Allocation数据的文件），.txt（包含Native Allocation数据的文件），.acm文件，.zip（包含.htrace、.rawheap和.binpb文件，或只包含.htrace文件）。从26.0.1版本开始支持导入.zip文件。

* 配置Profiler缓存路径：在③场景化模板选择区域，点击左上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/hv4M9JEnR-uRk639Xqow1w/zh-cn_image_0000002792863726.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D6F3F0C8881147FE91C7787BA3AACD00BEF3BC51D42BF050B84A2F504D3AAFF "点击放大")设置按钮，设置Profiler缓存文件的保存路径。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/h-He89xdSIiLGxzk4sJmVg/zh-cn_image_0000002821743621.png?HW-CC-KV=V1&HW-CC-Date=20261201T092123Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA51B971699D149C8E4D595EA1C9950DC68A73FD813E7FEE35B675FC826FA347)
