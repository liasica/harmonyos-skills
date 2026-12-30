---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-network
title: 网络诊断：Network分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 网络诊断：Network分析
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:42+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:b6e9caf898202ab331d4a919acee5a020d93332b2b4d366068c5ed2cc90d7c5d
---

## 功能介绍

DevEco Profiler提供Network模板，帮助用户在应用运行过程中查看HTTP协议栈网络信息和网络流量信息，HTTP协议栈包括请求分段耗时和请求具体内容，方便对网络问题进行调优。请求耗时按照以下五种阶段进行划分：DNS 解析、TCP连接、TLS连接、请求等待、接收响应，分别展示在各阶段的耗时，可以针对性的优化时延问题。同时，详情信息将展示每个请求中携带的信息，包含Request、Response侧及其携带的Header、Body、Cookie信息，方便网络问题定位。

Network模板支持的泳道包括：Network Traffic、Network Request、User Trace、ArkTS Callstack、Callstack。本文介绍Network Traffic、Network Request泳道，其他泳道的详细信息请参考对应模板内容。

* User Trace、ArkTS Callstack、Callstack泳道的介绍请参考[基础耗时：Time分析](ide-insight-session-time.md)。

**说明** 

* 任务分析前，需创建Network分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](deep-recording.md)，或在[会话区](ide-profiler-session.md)选择**Open File**，导入历史数据。
* 当前Network模板任务仅支持对Network Kit接口中Request 类型接口进行录制和调优。
* 由于隐私安全政策，已上架应用市场的应用不支持录制Network分析模板。

## 查看网络流量消耗信息

点击**Network Traffic**泳道，可在下方数据区查看录制过程中发生的网络流量消耗情况。

* **Summary**区域可以查看按照网络接口（Network Interfaces）维度统计每个类型的流量消耗，展示信息包含平均下行流量、下行总流量、下行数据包数、网络接口、平均上行流量、上行总流量、上行数据包数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/vsqJNo_kSH-2Tx5QGowOEA/zh-cn_image_0000002792862662.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF9432A13176500786658CC411C7EA828D0549311CACC2DAC88B816B5F15E781 "单击放大")
* **Details**区域将展示按时间戳排序的周期上报的网络数据，每个网络数据包含上报时间戳、持续时间、下行流量、下行流量包数、网络接口、上行流量、上行流量包数。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/RgIez4ZGT-yS0CBAbqsnow/zh-cn_image_0000002793022626.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F60494DA3011DDC44EF7B3E0B14038F0FC83971EA1B8F71B06133F9F82AEEAB "单击放大")

## 查看网络请求各阶段耗时

点击**Network Request**泳道，可在下方数据区查看录制过程中发生的网络请求数量变化。

* **Summary**区域可查看按照域名（Domain）维度统计展示网络请求耗时，展示信息包含域名、线程名称、数量、平均耗时、最大耗时、DNS解析/TCP连接/TLS连接/等待响应/接收数据平均耗时、DNS解析/TCP连接/TLS连接/等待响应/接收数据最大耗时。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/9ler9Zr5QRaY6zNlXV46dQ/zh-cn_image_0000002821822565.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8E11DF3E67A4831FA719D70FEB9EF94AFD1E5AB0A1B2BE708BD8CD06238E25D "单击放大")
* 选择任意Domain，**Details**区域将展示请求该Domain的所有网络请求耗时，展示信息包含请求ID、线程名称、请求url、重定向url、IP地址、总耗时、DNS 解析耗时、TCP连接耗时、TLS连接耗时、等待响应耗时、接收响应耗时、请求类型、状态码、使用的版本。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/x5rW9ZPtRGyMr9TSIb0fJw/zh-cn_image_0000002821822563.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EA43090F736A859B3C57A7DAB54DA10FC6DBD7CB58134473A38ACDD55C49FCA "单击放大")

  选择Details中某条数据，泳道区域将以虚线框展示其耗时方块，右侧**More**区域展示该请求的Request Headers、Response Headers、Response Body。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/sYf2YHP8RgurKxcUyFRIYQ/zh-cn_image_0000002821822567.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D4455614427DF844FE776D2211158CA3DB3E5838E032FBD1683F0065FC71459 "单击放大")

  定位到可能造成网络卡顿的网络请求，点选其耗时方块，可以看见该请求各阶段耗时。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/6Hqoq6SrQDSEfQbE8MytXg/zh-cn_image_0000002793022634.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FC73BFA6F38CBC3FDD6FAD771547CA853824995B32238BB75F97630C0EDB48C "单击放大")

## 分析启动过程网络问题

DevEco Profiler的Network分析任务，提供了启动过程网络问题分析能力，协助开发者解决启动过程的网络问题。

针对调测应用的当前运行情况，DevEco Profiler对其做如下处理：

* 如选择的是已安装但未启动的应用，在启动该分析任务时，会自动拉起应用，进行数据录制，结束录制后可正常进入解析阶段。
* 如选择的是正在运行的应用，在启动该分析任务时，会先将应用关停，再自动拉起应用，进行数据录制，结束录制后可正常进入解析阶段。

具体操作方法为：在任务列表中单击Network任务后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/rbr_-ndCQKW4gtRjILKXEg/zh-cn_image_0000002821822573.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BE44BC8DE632C9738B314BE9D7965B760CF4054D4D81CAE0D8FF50964932639 "单击放大")按钮。

在分析结束后，呈现出的数据类型以及相应的处理方法，与非启动过程的分析相同。
