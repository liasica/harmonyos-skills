---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-cpu
title: CPU活动分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > CPU活动分析
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:53+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:fa2ecb240696aba971e9bb9223e07f54e1caf522d361b448f6629c1ac5b64612
---

## 功能介绍

开发者可使用DevEco Profiler的CPU场景调优分析，在应用或元服务运行时，实时显示CPU使用率和线程的运行状态，了解指定时间段内的CPU资源消耗情况，查看系统的关键打点（例如图形系统打点、应用服务框架打点等），进行更具针对性的优化。

CPU模板支持的泳道包括：Energy、CPU Core、Process。本文介绍CPU Core、Process泳道，Energy泳道的详细信息请参考[能耗诊断：Energy分析](ide-profiler-energy.md)。

**说明** 

任务分析前，需创建CPU分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](deep-recording.md)，或在[会话区](ide-profiler-session.md)选择**Open File**，导入历史数据。

## 查看各CPU使用情况

1. **CPU Core**泳道显示当前选择调优应用或元服务的CPU的使用率，在泳道右侧**options**下拉列表中选择显示内容：
   * Slice and Frequency：每个子泳道包含时间片和频率两部分，时间片显示占用该CPU核心的进程、线程。
   * Usage and Frequency：每个子泳道包含CPU核心使用率和频率两部分。

   框选主泳道，可对所选时间段内的CPU使用情况进行汇总统计，可查询多时间片的进程维度统计信息、线程维度状态统计信息、线程状态统计信息、状态分类统计信息，以及所有时间片的数据统计信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/6CTlxwZUQWmF2L0EskLKGQ/zh-cn_image_0000002793023284.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=45107CBC222CB4FE577AE70A0AEE6C280AFB0326B6203A365E8C7A48040D4087 "单击放大")
2. 将其展开，子泳道显示各CPU核心调度信息、各CPU核心频率信息以及各CPU核心使用率信息。

   **说明** 

   将鼠标悬浮在某时间片上时，能够置灰非同进程时间片，通过此方法可以确定时间片的关联性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/ATRUAsQBR3m_s3LLo8PESA/zh-cn_image_0000002793023286.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=5083B750E61CD4740CFB3ACCA3A94505920B9B5A82D65594171244212CFE6C0D "单击放大")
3. 指定时间片，查看统计信息。
   * 单击某个运行状态的时间片，可查询这个时间片的基本运行信息及调度时延信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/C5kjJppwRLmTIoJFQshsJg/zh-cn_image_0000002793023292.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=181C429300841728557A18BFE0DFDB002F6F677E8CD7DCA6655C259985A4BA8C "单击放大")
   * 框选多个时间片，则可查询多时间片的进程维度统计信息以及所有时间片的数据统计信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/_S0CSw3lQt2REgLg_0SCXg/zh-cn_image_0000002792863332.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D63D7B85BA25BFBE6341F217344244B509AF2A5088627BA7837B29BD70EAC55 "单击放大")
   * 开启"View Integrated Scheduling Chain"后，点击CPU时间片泳道的节点可以查看某一个CPU运行线程的完整唤醒调度链。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/k3HgmAjKTFqNbDnQFffJ2g/zh-cn_image_0000002821743237.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5EAECD90E643E1237C54F42EE815AAF7E6C4FCE3652A83486567DFB257CBD60 "单击放大")

## 查询进程详情

单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/kbHh6PGqQkSx1iOp9ubblQ/zh-cn_image_0000002821743241.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E96F409C495DE01F8777CFBBF43C5CBDA9D1E6A24C3B3BCAEA60AEA40067991 "单击放大")按钮，可以设置是否为精简模式。精简模式下，trace数据量将大幅减少，主要采集当前进程、大桌面进程和render\_service进程的trace数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/3uwJJ7MWTS-g5VH5VarVAw/zh-cn_image_0000002792863322.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=967824212EEFCE9CA8F13831925056369A982E982BD735A90D14315B2EED49D7 "单击放大")

进程泳道显示进程对各CPU核心的占用情况。展开进程泳道，显示进程下的线程列表以及线程的运行状态。

* 单击运行状态的时间片，显示线程在该片段的运行详情，包括起始时间、持续时长、运行状态、频率、线程优先级、所属进程、所属线程、上一运行状态、下一运行状态、唤醒线程，支持跳转到上个或者下个线程运行状态，支持跳转到唤醒线程状态等。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/bwkor57lQzeUkX_7dQmzgg/zh-cn_image_0000002821823241.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=47C0FD590E878E3B4C188C71AF63E417E090C760E61A6E2136DF6AE53DC06FCA "单击放大")
* 框选Thread泳道中多个运行状态的时间片，可查看此时间段内的不同运行状态的线程的统计信息，包括总耗时时长、最大耗时、最小耗时、平均耗时、处于当前状态的线程数量以及线程中的中载和重载数据统计。

  **说明** 

  中载、重载数据每100ms做一次统计，24ms < Running时长 ≤ 48ms 记为中载，Running时长大于48ms记为重载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/8wtomjV3QjSpmM5629HgyQ/zh-cn_image_0000002821823233.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=82B3FE68907B925FA5D9F33EE098BE18BEA5BADB1621ABBBBBAD32531BB292DB "单击放大")
* 框选应用进程Process主泳道，可查看此时间段内该进程下的线程并行度统计信息。并行度数据每100ms做一次统计，可以查看100ms内运行的总线程数量、各线程并行的总时间和并行度。点选某一行，可以查看对应线程编号和运行时间段。

  **说明** 

  并行度（Parallelism）取值范围是[1,CPU核数]，数值越小代表并行度越低。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/z519eXUcSUSdn2-gmvgUAg/zh-cn_image_0000002793023288.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=F46CA23F76B47D95732926719A14EE6DEA5D92BD795052196003A2F43FD34B3E "单击放大")

## 查看Trace详情

当存在Trace任务时，可在对应的线程泳道查看到当前线程已触发的Trace任务层叠图。选择待查询的Trace。

* 点选泳道中的Trace片段，可查看单个Trace详情，包括名称、所属进程、所属线程、起始时间、持续时长、深度等。

  **说明** 

  + 如果用户对线程进行了自定义打点，在此处亦可查看到对应的User Trace打点信息。
  + 从所在线程名称可分辨当前Trace的类型，系统Trace对应的线程名称为“线程名+线程号”，User Trace对应的线程名称为“打点任务名”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/8Vo8ctvkTsGALwrCK5PHlA/zh-cn_image_0000002821823231.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=E11C77FF56A71915FA8D30DCA1A64DA9897D3DC7F4B4143B258E1077FAAAC5CD "单击放大")
* 框选多个Trace片段，可查看到Trace统计信息列表，包括Trace名称、此类Trace的总耗时、单个Trace的平均耗时、以及该时间段内该类Trace的触发次数等。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/KFdOmjQmTD25TmL_GjHyrw/zh-cn_image_0000002821743245.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A390E3184BE3081B2251C34E74E7B07CD277D8BED6FEA25B4B3A7EA420D6216 "单击放大")
