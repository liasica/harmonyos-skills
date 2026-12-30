---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-session
title: 会话区
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > DevEco Profiler调优工具简介 > 会话区
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:41+08:00
doc_updated_at: 2026-12-29
content_hash: sha256:77c78044215fb0844bf6b9761a4b8130a82b714ec8cc6b4edeab544411eaf646
---

DevEco Profiler左侧为会话区，可以分为三个部分。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/atStgBDnSM-gZhMN3qxs2A/zh-cn_image_0000002813880214.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC7A50C3BC034B6AE73FF8DF981186584528CE1046FAEF50DC40158DC3D7832F "单击放大")

① 调优目标选择区域。用于选择设备及要分析的应用和进程。

② 会话列表区域。

* 记录当前已创建的调优分析会话，默认显示实时监控（Realtime Monitor）任务，每个会话包含：会话名称（图例中的"Launch"）、当前状态（图例中的"Recorded"）、录制时长（图例中的"7s 605ms"）；单击列表中会话后，右侧数据区将显示具体的数据内容；会话支持拖拽方式调整顺序。
* 录制/删除会话：将鼠标悬停在图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/VWvwmkTwSB-OI-oSKlbGdw/zh-cn_image_0000002793023686.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAA0395FA3D7175BCA4238B9E9A91D702D591EEC715A57B896AF1A3E6A7169D0)上，会话要观测的调优对象的基本信息会以Tooltip形式展示。点击右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/V59rcJ8STIy-i0XrmOEPkQ/zh-cn_image_0000002821823625.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=A04160A403467E636573DA86FDA855CC15C0BAD5E8A1B1244FA7E83D5FBB6F6E)/![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/RlorxxEiQVuwiqhbi-AK_Q/zh-cn_image_0000002793023676.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=E43B6DE2666059C778C2BFBDAFF8384D8DEDF3329CA7F71FFAA13D87006B33B4)按钮，开启/停止会话录制，开发者可以操作应用复现性能劣化场景；录制完成出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/MQ2dQitSQ7G8SOkVMLJFlQ/zh-cn_image_0000002793023684.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DBCF149C50D20B6DF4D17AA3876312AC597266B27585772953012B8D419A0FF)图标，表示数据处于解析状态，请等待解析完成。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/KUKnF3YES5SNuM1Pz8S4vw/zh-cn_image_0000002793023692.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=18D0CADD3AC574819518ADC0F6A449B86B1FA77A54A24C43F045941023278C54)将删除该会话。

**说明** 

* 仅成功录制或导入的session可长期存留在任务列表中；录制失败或未启动录制的session，在设备/应用切换时自动从任务列表中清除。

* 数据导出：待数据解析完成后，会话便会进入数据展示状态，将数据可视化展示到右侧的数据区中。此时可以点击会话面板中出现的数据导出按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/XYFxJRsJQ9KBVjQu8RBosA/zh-cn_image_0000002792863718.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=0440A21D0E8A7B5DB15FF14B6E4C52CFEDDEE1701DAA7B5207ED642850B3C179)，将录制到的数据导出到本地进行保存，借助这个能力，开发者可以方便地在团队内共享录制到的性能数据，也可以防止采集到的性能数据丢失。
* 查看会话：会话区存在活跃会话和历史会话两种，活跃会话可直接看到，历史会话需要点击**View Successful Sessions**查看，两种会话总数量不超过15个。开发者主动选择新的调优目标后，相关会话进入历史会话。历史会话中支持删除会话和数据导出。

③ 场景化模板选择区域。

* 创建会话：DevEco Profiler提供[Frame](ide-insight-session-frame.md)、[Launch](ide-launch-overview.md)、[Snapshot](ide-insight-session-snapshot.md)、[Allocation](ide-insight-session-allocations.md)、[ArkUI](ide-arkui-analysis.md)、[ComMemory](ide-commemory.md)、[Energy](ide-profiler-energy.md)、[ArkWeb](ide-profiler-arkweb.md)、[Network](ide-profiler-network.md)、[Concurrency](ide-parallel-concurrency-analysis.md)、[GPU](ide-profiler-gpu.md)、[Time](ide-insight-session-time.md)、[CPU](ide-insight-session-cpu.md)、[FileSystem](ide-profiler-filesystem.md)等场景化分析模板，提供对不同性能问题场景的数据分析方案，选中任意模板图标，点击下方**Create Session**按钮，即可创建出一个全新的会话。
* 数据导入：在③场景化模板选择区域，点击**Open File**按钮，即可选择数据进行导入。当前支持导入.insight，.htrace， .ftrace，.heapsnapshot，.rawheap, .sys，.perfdata，.data，.nas（包含Native Allocation数据的文件），.txt（包含Native Allocation数据的文件），.acm文件，.zip（包含.htrace、.rawheap和.binpb文件，或只包含.htrace文件）。从26.0.1版本开始支持导入.zip文件。

* 配置Profiler缓存路径：在③场景化模板选择区域，点击左上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/q677Yy0gTnufRmYMP-BvPw/zh-cn_image_0000002792863726.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F75AB563CB42F05CC5D8D4AB8F6933C26B9FBDDE0C53B56F51CA2B711202E6A "单击放大")设置按钮，设置Profiler缓存文件的保存路径。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/1Ot8jg0PRUqCqFy_a3Nw6w/zh-cn_image_0000002821743621.png?HW-CC-KV=V1&HW-CC-Date=20261230T011641Z&HW-CC-Expire=31536000000&HW-CC-Sign=10FF512C648FE29A1787C3E43F42CFC47BA6A54BD358A235F3E8CF2BEA659B23)
