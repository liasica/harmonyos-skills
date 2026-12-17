---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-native-allocation-case
title: 案例：Native内存泄漏分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 基础内存：Allocation分析 > 案例：Native内存泄漏分析
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:38+08:00
doc_updated_at: 2026-11-27
content_hash: sha256:6fd0baa871ba68e57afa906eadbbf6a8d0d83091eac074ea6a70c5f813cc40a8
---

本案例介绍如何判断应用存在Native内存泄漏。

[6.1.0(23) Beta1](../harmonyos-releases/overview-610.md#section174491130173414)以下版本，通过Native Allocation泳道找出Native内存泄漏的原因。

[6.1.0(23) Beta1](../harmonyos-releases/overview-610.md#section174491130173414)及以上版本，通过All Heap泳道找出Native内存泄漏的原因。

## 初步识别内存问题

1. 使用[实时监控功能](realtime-monitor.md)对应用的内存资源进行监控。正常操作应用，观察运行过程中Memory泳道的变化。

   当在一段时间内应用内存没有明显增加或者在内存上涨后又逐渐回落至正常水平，则基本可以排除应用存在内存问题；反之，在一段时间内不断上涨且无回落或者内存占用明显增长超出预期，那么则可初步判断应用可能存在内存问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/He4YcZqAQamGypT0ZKUz5w/zh-cn_image_0000002792862588.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=60C5A7C34ACD8898B55E74F0D44F0D553EE24950B888A90B81A945F53EFAB963 "单击放大")
2. 当从实时监控页面初步判断应用可能存在内存问题后，通过[深度录制](deep-recording.md)抓取应用内存在问题场景下的详细数据，初步定界问题出现的位置。Memory泳道存在Allocation或Snapshot模板中，使用Allocation或Snapshot模板录制均可。
3. 以Allocation模板为例，创建模板后，将模板中的其余泳道去除勾选，仅录制Memory泳道的数据。

   **说明** 

   其余泳道会抓取内存分配、内存对象等数据，为避免额外开销和影响分析，建议先排除录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/mFZQqf2DR2G99vshu01b_g/zh-cn_image_0000002792862580.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=1822D2318BF1378F3EB852B349C86B4EE2E25CF3F44B5310F4C16987E73EA59E)
4. 点击三角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/AKSR9tVYQjG9kgGG8lQqwg/zh-cn_image_0000002821822489.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=96C6845FC31ABDD1EA6771E293F16E0C2B570D5A75049C70346271FD6D18B0C9 "单击放大")即开始录制。
5. 录制过程中，不断在问题场景操作应用功能，放大问题便于快速定界问题点。
6. 点击下图中方块按钮或者左侧停止按钮结束录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/WkPCr155Ql6shonxzSew0Q/zh-cn_image_0000002821742497.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=25E5C3F0F2BA1496675500502539EC354319DC0256E8EF1A602E10E1B32E25E4 "单击放大")
7. 录制完成后，展开Memory泳道，其中Native Heap表示Native内存，主要是应用使用到的一些涉及Native API所申请的内存以及开发者自己的Native代码所申请使用的堆内存（通常是C/C++），这部分内存需要开发者自行管理申请和释放。

   当Native Heap有明显的上涨，说明Native内存上可能存在内存泄漏，可以使用[Allocation模板](ide-native-allocation-case.md#section776643810160)进行下一步分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/ChXkwj8NQBWjoK6HPbx7oQ/zh-cn_image_0000002793022552.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=850C8AE52708695B684C0CD77A01263F66DF26D93B109A0EB94B0D508250E121 "单击放大")

## 使用Allocation模板分析Native内存问题（DevEco Studio 6.1.0 Beta1及以上版本）

### 录制模板数据

1. 连接设备后，点击应用选择框选择需要录制的应用，选择**Allocation**模板，点击Create Session或双击Allocation图标即可创建一个Allocation的录制模板。
2. 创建模板后，点击三角按钮即开始录制。

   **说明** 

   如果要分析启动内存，单击Allocation任务后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/3uSyr3r1Sy6LkCLGLNcgqQ/zh-cn_image_0000002821822475.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=3732F79127DA1951ECC370A795DCB0480DDD29787744D0F92A689E2156CC58ED "单击放大")按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/I33269h5QUuA5oNkrT8ouA/zh-cn_image_0000002821822471.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=09442A634B12A9C54B51C357D0D09DA3971B1ABE5A7CBAB26ABBA3AA3BF8B672 "单击放大")
3. 操作应用复现问题场景，并在问题复现完成后，点击下图中方块按钮或者左侧停止按钮结束录制。

   **说明** 

   默认使用统计模式采集数据。该模式下工具的采集性能更好、负载更低。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/wgz-HZXdQICkHE9ILmx4MA/zh-cn_image_0000002821742485.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DBD2E819C75B2AA5FE3B0BF02D3148F0A577BBBC85D90B9A9BD4346935EB8F4 "单击放大")

### 分析Native数据

1. 框选All Heap中的Native Heap子泳道。

2. 在下方详情区的“Statistics”页签中选择Created & Existing。
   * All Allocations：框选的时间段的所有分配内存信息。
   * Created & Existing：默认选中，在框选范围的起点之后分配的，且在框选范围的终点之前没有释放的内存数据。
   * Created & Released：在框选范围的起点之后分配的，且在框选范围的终点之前已经释放的内存数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/pIUZgKQQQAqfiDgEEUPcQw/zh-cn_image_0000002793022542.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=0828B40341C99426EF6F2D053ABE81FB1E1397AB113B891B60E52B428DB021A8 "单击放大")
3. 切换到“Call Trees”页签，该部分数据展示了详细的内存分配栈信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/nz9uQfWwRIy7YkzzG8CnaA/zh-cn_image_0000002821742491.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDB6EEAA11CFE6A96B889C7298864C58016F05E22ACAFF54FFF952C70FCEC568 "单击放大")
4. 优先在内存分配栈信息中寻找与业务代码强相关的Symbol Name，即Category中为亮色。从上图中看，主要泄漏点在业务代码侧，需要结合业务代码进行分析。

   **说明** 

   * Category中亮色代表开发者调用栈，灰色代表系统调用栈。
   * 栈帧中主要为Native栈，为便于开发者分析Native的函数热点，工具提供了符号导入的能力，若需要查看这部分信息，需要导入相应版本的带符号的so库（具体参考[离线符号解析](ide-profiler-data.md#section11376118192614)）。

## 使用Allocation模板分析Native内存问题（DevEco Studio 6.1.0 Beta1以下版本）

### 录制Allocation模板数据

1. 连接设备后，点击应用选择框选择需要录制的应用，选择**Allocation**模板，点击Create Session或双击Allocation图标即可创建一个Allocation的录制模板。
2. 创建模板后，点击三角按钮即开始录制。

   **说明** 

   如果要分析启动内存，单击Allocation任务后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/XXRpJwUlSi-dUjlmdVrFLQ/zh-cn_image_0000002792862570.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECE22F843785D77A4480764880115D64B369FB0F8BBA5887002D3E4C3F43D3B8 "单击放大")按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/ecmkehAtR-iBhjDX9VRH2Q/zh-cn_image_0000002792862568.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9AEBE8F43EDAB657B7F50F82316707BE8079F79CAC9BC47B43235FACBFAF37C "单击放大")
3. 操作应用复现问题场景，并在问题复现完成后，点击下图中方块按钮或者左侧停止按钮结束录制。

   **说明** 

   默认使用统计模式采集数据。该模式下工具的采集性能更好、负载更低。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/FOqmkLUuTG2mZQu2_I1oDQ/zh-cn_image_0000002792862576.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=2460E84C7CF55AFAFF9FE29579B3E2A7E3B50F57362154154FCBEAC455260636 "单击放大")

### 分析Native数据

1. 框选Native Allocation泳道或子泳道。两个子泳道All Heap和All Anonymous VM分别代表使用malloc和mmap函数分配的内存情况。

2. 在下方详情区的“Statistics”页签中选择Created & Existing。
   * All Allocations：框选的时间段的所有分配内存信息。
   * Created & Existing：在框选范围的起点之后分配的，且在框选范围的终点之前没有释放的内存数据。
   * Created & Released：在框选范围的起点之后分配的，且在框选范围的终点之前已经释放的内存数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/8lgp6_lgR2CQq9zIXMPX2Q/zh-cn_image_0000002821742489.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E7752EC85D10580D9B5FCD5059E08D21B09F97BB759A55A03EF03425BCFDE5A "单击放大")
3. 切换到“Call Trees”页签，该部分数据展示了详细的内存分配栈信息，同样需要选择Created & Existing。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/vDXScYGMQrKCvrCWFIkQ6w/zh-cn_image_0000002792862582.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F06E03D33B87393DE7F0B0DC72D6421B10D86BB483130BB2B4399E5BB81345E "单击放大")
4. 优先在内存分配栈信息中寻找与业务代码强相关的Symbol Name，即Category中为亮色。从上图中看，主要泄漏点在业务代码侧，需要结合业务代码进行分析。

   **说明** 

   * Category中亮色代表开发者调用栈，灰色代表系统调用栈。
   * 栈帧中主要为 Native 栈，除了应用本身编译的一些so及带有部分接口信息的so信息外，其他系统库部分仅展示so库与函数偏移信息，若需要查看这部分信息，需要导入相应版本的带符号的 so 库（具体参考[离线符号解析](ide-profiler-data.md#section11376118192614)）。

更多高频泄漏场景和Native内存泄漏分析案例请参考[开发态快速定位Native泄漏](../doccenter-app-quality/bpta-native-leak-in-develop.md)。
