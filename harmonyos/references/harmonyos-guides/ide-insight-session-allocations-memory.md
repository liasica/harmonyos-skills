---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-allocations-memory
title: 内存分析介绍
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 基础内存：Allocation分析 > 内存分析介绍
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:53+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:8415eade5804894499aaa9c0bee94eb62b683b5eee1d677881e92a4a5d9be8c5
---

## 操作步骤

### DevEco Studio 6.1.0 Beta1及以上版本

在设备连接完成后，可按照如下方法查看内存分析结果：

1. 构建应用前请参考[模块级build-profile.json5文件](ide-hvigor-build-profile.md)，增加strip字段并赋值为false，不移除当前模块.so文件中的符号表、调试信息。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/MX6k-3enRv6Bm4OJriDP0w/zh-cn_image_0000002793022976.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A61F2364A7F1E38FD7F1F54B341B3CC06BC43F0D8C513994D05108CE5AEC102)
2. 创建Allocation分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](deep-recording.md)，在录制前单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/znHbERhWTMmRY1U5Zy0p1Q/zh-cn_image_0000002821742903.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=9699B1B27514CCCAF969682401686A06B52CB5323BE300D369474037206D431A "单击放大")指定要录制的泳道，或在会话区选择**Open File**，导入历史数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/lcOZqHm1QuKvBfYBIv8QNw/zh-cn_image_0000002821742925.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DC90B962E0E372F4AE3CBE655FF32BAFD676D0F996459AC30B4C8ECE4B7E09F "单击放大")

   **说明** 

   * 在任务录制过程中，单击分析窗口左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/7CVxc38_R5GyhhMWvHjr3Q/zh-cn_image_0000002793022942.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=569A4D4ED47A4D102004BCEF9FFD7CA52FC6B30561572326A6FC686B0EFCFAB1 "单击放大")可启动内存回收机制。
   * 当方舟虚拟机的调优对象的某个程序/进程占用的部分内存空间在后续的操作中不再被该对象访问时，内存回收机制会自动将这部分空间归还给系统，降低程序错误概率，减少不必要的内存损耗。

   * **Memory泳道**：显示当前进程的物理内存使用情况，计算方式为PSS+GL+Graph。PSS表示进程独占内存和按比例分配共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/lk_8rso1RqexAdRlX1INHw/zh-cn_image_0000002821822917.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2EE570F99B8B2D31A4A00E2A2F0B0496EBF39117E2D27F2F78DACBBE518F1CE)

     展开Memory泳道，子泳道展示的是按照内存类型将进程PSS值拆分开的各个维度的内存信息，包含ArkTS Heap、Native Heap、GL、Graph、Guard、AnonPage Other、FilePage Other、Dev、Stack、ArkWeb PA、JS Heap、.hap、.so、.ttf。默认展示其中的五个子泳道，可以点击主泳道的options标签并勾选其他子泳道查看其他子泳道。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/ImIBxTojQKu2JEfilqQb5Q/zh-cn_image_0000002821822947.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2612F16B410571756F442294B5947F5A32532AF734DA33D5A0DD99EDBD1EE99 "单击放大")

     | 子泳道 | 说明 |
     | --- | --- |
     | ArkTS Heap | ArkTS堆的内存占用。 |
     | Native Heap | Native层（主要是应用依赖的so库的C/C++代码）使用new/malloc分配的堆内存。 |
     | GL | 包括应用和RS，应用为纹理内存，RS为纹理和图形渲染内存。 |
     | Graph | 该进程按去重规则统计的dma内存占用，包括直接通过接口申请的dma buffer和通过allocator\_host申请的dma buffer。 |
     | Guard | 保护段所占内存。 |
     | AnonPage Other | 其他所有匿名页所占内存（非heap、anon:native\_heap、anon:ArkTS heap开头的匿名页）。 |
     | FilePage Other | 其它映射到文件页但不能被归类到.so/.db/.ttf类型的内存占用。 |
     | Dev | 进程加载的以/dev开头的文件所占内存。 |
     | Stack | 栈内存。 |
     | ArkWeb PA | 26.0.0版本新增。  Malloc内存分配。 |
     | JS Heap | 26.0.0版本新增。  ArkWeb Render进程JS堆内存占用。 |
     | .hap | 进程加载的.hap文件所占内存。 |
     | .so | 进程加载的.so动态库所占内存。 |
     | .ttf | 进程加载的.ttf字体文件所占内存。 |
   * **ArkTS Allocation泳道**：用于显示方舟虚拟机上的内存分配信息。该泳道默认不展示，如需录制该泳道数据，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/kM4FA-VuTHeOir9mKdCmdQ/zh-cn_image_0000002821742907.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=47EBCB276BDBF6CDE4D04839F84411B7D92C15D79372D87611675465F5B30E06 "单击放大")图标，勾选ArkTS Allocation泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     **说明** 

     + 该泳道即将下线，推荐使用[Snapshot模板](ide-insight-session-snapshot.md)分析ArkTS内存泄漏。
     + 由于较大的性能开销可能导致卡顿/卡死问题，ArkTS Allocation暂不支持和如下泳道同时录制：
       - ArkTS Snapshot泳道
       - All Heap & Anonymous VM泳道
       - All Heap泳道
       - All Anonymous VM泳道
       - System Resources泳道
       - Graphic Memory泳道
       - Native Leaks泳道
   * **ArkTS Snapshot泳道**：DevEco Studio 6.1.0 Release版本新增，用于抓取ArkTS堆内存快照，结束录制时会自动录制一次快照，默认不支持录制该泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     从26.0.0版本开始，ArkTS Snapshot泳道支持解析内存对象，具体操作请参考[解析内存对象](ide-snapshot-basic-operations.md#section12167134834913)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/WDdUtPhLQKmBV_2ikqh-9Q/zh-cn_image_0000002793022932.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=34FAC685655E5F61E67F84E4B14C33E45F81A88B4C9EAD83D80620222004633E "单击放大")
   * **All Heap & Anonymous VM泳道**：用于显示具体的Native内存分配情况，包括静态统计数据、分配栈、每层函数栈消耗的Native内存等信息。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/P3Io7aEBQeSEjK8J2FcT-A/zh-cn_image_0000002821822883.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=61772F196CF1A34FA6F826EE3C5C6A51D5BA3501E6F0ACE6ECAD1693B32A3F3D "单击放大")按钮，可以设置是否为统计模式、回栈模式、JS回栈、JS回栈深度、Native回栈深度、开启异步栈缝合等，设置项的具体说明请参考下表。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/wFVw1Eo2SfOpqkfTHUo9nw/zh-cn_image_0000002824577291.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BBCB59BC7F1F8568319D52CCFC37A6753F35854DE3AB47DDD1F1EA98671AD24 "单击放大")

     | 设置项名称 | 说明 |
     | --- | --- |
     | Statistics Mode | 该项配置代表是否开启统计模式采集数据，默认开启。开启后，数据会每隔Sampling Interval中设置的时间从设备端汇总并返回。关闭后，处于非统计模式，每次内存分配后数据会实时从设备端返回。 |
     | Sampling Interval | 统计时间间隔。仅在统计模式下需要设置，可设置范围为1s~3600s，默认为10s。 |
     | Collect Only Unreleased Memory Events | 26.0.0版本新增。  在录制阶段，控制是否保留已释放内存的调用栈数据，默认开启。  开启时，尽量丢弃已释放的调用栈数据，保留未释放的调用栈数据，关注内存泄漏问题定位，减少对被调优应用的性能影响。  关闭时，保留全部申请和释放内存调用栈数据，需要分析内存分配和释放的完整生命周期，如排查内存抖动等问题。 |
     | All Heap & Anonymous VM Filter Size | 最小跟踪内存，该参数表示最小抓取的内存大小。  可配置范围为0-65535Bytes，默认为1024Bytes。 |
     | Sampling Size | DevEco Studio 6.1.1 Release版本新增。  内存数据采样大小，可配置范围为1-1048576Bytes，默认为4096Bytes。  配置后，仅对Native Heap和All Anonymous VM泳道中的mmap类型数据生效。 |
     | Backtrace Mode | 内存分配栈回栈模式。当前提供FP和DWARF两种回栈模式。FP回栈是通过帧指针（FP寄存器）链接栈帧，直接遍历调用链。DWARF回栈是基于编译器生成的DWARF调试信息进行栈回溯。默认FP回栈。  若选择FP回栈模式，支持配置JS Backtrace Depth（JS回栈深度）和Native Backtrace Depth（Native回栈深度）设置项；若选择DWARF回栈模式，支持配置Backtrace Depth（回栈深度）。  FP回栈性能更好，但在某些特定场景下（例如so的编译参数控制），FP回栈可能失效，此时可选择DWARF回栈尝试。 |
     | Record JS Stack | 是否开启JS回栈。开启后，系统回栈时会自动从Native向JS层回栈，完成Native到JS的栈缝合，适合ArkTS/JS代码调用Native的场景。  在DevEco Studio 6.1.0 Beta2之前版本，默认关闭。  从DevEco Studio 6.1.0 Beta2版本开始，默认开启。 |
     | JS Backtrace Depth | JS回栈深度。可配置范围为1-128，默认10层。 |
     | Native Backtrace Depth | Native回栈深度。可配置范围为5-100，默认10层。 |
     | Backtrace Depth | 回栈深度。仅当Backtrace Mode选择为DWARF模式的情况下存在，其层数代表着JS与Native的共同回栈深度。可配置范围为5-100，默认20层。 |
     | Sync Backtrace Depth | DevEco Studio 6.1.1 Beta1版本新增。  同步回栈深度。仅当Record Async Stack开启的情况下存在，其层数代表着JS与Native的共同同步回栈深度。可配置范围为5-100，默认20层。 |
     | Record Async Stack | DevEco Studio 6.1.1 Beta1版本新增。  用于开启[异步栈缝合](ide-profiler-glossary.md#section58492173810)，默认关闭。仅当Backtrace Mode选择为FP模式时，支持开启。  26.0.0以下版本，开启后，异步回栈时支持多回一层异步栈帧，最大异步回栈层数为16层。  26.0.0及以上版本，支持通过Async Nesting Depth和Async Backtrace Depth设置异步栈嵌套层数和回栈层数。 |
     | Async Nesting Depth | 26.0.0版本新增。  异步栈嵌套层数，可配置范围为[1,16]，推荐范围为[3,10]，默认为3。  仅当Record Async Stack开启时，支持设置。 |
     | Async Backtrace Depth | 26.0.0版本新增。  异步回栈层数，指每个异步栈中显示的最大层数，可配置范围为[1,256]，推荐范围为[16,32]，默认16层。  仅当Record Async Stack开启时，支持设置。 |
     | Record Data Range Options | DevEco Studio 6.1.0 Release版本新增。  从26.0.1版本开始，新增ArkTS Heap设置项，勾选该设置项后才可录制ArkTS Heap泳道数据。  用于设置采样数据范围，包含Malloc、Local Handle和Global Handle，默认勾选Malloc。  + Malloc记录malloc系列函数的内存分配。 + Local Handle用于管理JS对象生命周期的引用句柄（napi\_value），仅支持Phone和PC设备。 + Global Handle允许用户管理ArkTS/JS值的生命周期的引用句柄（napi\_ref）。 |

     **说明** 

     + 若勾选Local Handle，在应用生命周期内首次录制时会重启应用。若应用在生命周期内被强制终止后重启，再次录制时仍会重启应用。
     + 最小跟踪内存设置的数值越小，回栈深度越大，这可能会导致DevEco Profiler卡顿，请根据应用实际的调测情况进行合理设置。
     + 最小跟踪内存设置的数值大小不影响Local Handle和Global Handle。
     + 统计模式适用于不关注单次分配，但关注应用较长时间的内存变化，将指定的采样间隔内的数据做合并统计，以达到降低处理数据量，提高录制效率和时长。Sampling Interval设置为近似值，将尽可能在接近这个时间内做统计汇总，会有不超过1s偏差，不影响内存分配的正确性。
     + 使用统计模式时，录制的结束时间需要是Sampling Interval即采样周期的整数倍，例如当采样周期是10s时，停止录制时间建议在11s+/21s+，以此类推，留出余量给系统做数据处理与传输。
   * **All Heap泳道**：用于显示Heap类型数据之和。展开主泳道，包括Native Heap、ArkTS Heap、JS Heap、JS Heap(ArkWeb-PA)四条子泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。
     + Native Heap子泳道：用于显示Malloc、ArkLocalHandle和ArkGlobalHandle内存分配。
     + ArkTS Heap子泳道：用于显示ArkTS对象内存分配。
     + JS Heap子泳道：用于显示JS对象内存分配。
     + JS Heap(ArkWeb-PA)子泳道：26.0.0版本新增，用于显示ArkWeb中Malloc内存分配。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/_KVyi3r5ToCirf0QtZsslg/zh-cn_image_0000002792862964.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=B87AD1AB36D27DD6297EF819C8EF810E35CD6D85F5AC492F9C4FC84BE3B09B92 "单击放大")
   * **All Anonymous VM泳道**：用于显示匿名内存使用分布。展开主泳道，包括VM:ION、VM:ASHMem、VM:.so、VM:others四条子泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。
     + VM:ION子泳道：用于显示DMA内存分配数据。
     + VM:ASHMem子泳道：用于显示匿名共享内存。
     + VM:.so子泳道：用于显示.so文件内存消耗。
     + VM:others子泳道：用于显示除ION、ASHMem、**.**so外的mmap类型数据。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/EfmXoRd4TnK9xC-6oGgGpQ/zh-cn_image_0000002821822875.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8283A5CB39D5ED2147F12B577F0080BBF11A24DF86D261AE2574D1D60D5503D "单击放大")
   * **System Resources泳道**：DevEco Studio 6.1.0 Beta2版本新增，用于显示进程的系统资源使用情况。展开主泳道，包括File Descriptors、Threads两条子泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。
     + File Descriptors子泳道：用于显示进程的文件句柄使用情况。
     + Threads子泳道：用于显示进程的线程使用情况。

     **说明** 

     泳道录制时可选的设置项具体请参考[All Heap & Anonymous VM泳...](ide-insight-session-allocations-memory.md#li1060214731415)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/hn2Z0hp8TPa_vHPC1iMs2Q/zh-cn_image_0000002821822877.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A808739D77B6C5EE5053DA4E56D04BFA0A0A2E18954F47EF25BF7C7841740F6 "单击放大")
   * **Graphic Memory泳道**：用于显示图形渲染相关的内存分配情况。该泳道默认不展示，如需录制该泳道数据，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/clZKEUEsSpW_RDDGIGNs9A/zh-cn_image_0000002793022936.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=C543C82596C907E007B525B0081739C899F9EA7DF6A42C647071872FB3F23AB2 "单击放大")图标，勾选Graphic Memory泳道。展开主泳道，包括Vulkan、OpenGL ES、OpenCL三条子泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。
     + Vulkan子泳道：用于显示GPU\_VK类型的内存分配数据。
     + OpenGL ES子泳道：用于显示GPU\_GLES类型的内存分配数据。
     + OpenCL子泳道：用于显示GPU\_CL类型的内存分配数据。

     **说明** 

     泳道录制时可选的设置项具体请参考[All Heap & Anonymous VM泳...](ide-insight-session-allocations-memory.md#li1060214731415)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/JQy54iJQRWeIKx6t2DqE1g/zh-cn_image_0000002792863020.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6CF1C1A0808B8B075B0CF919E63C41F82A89629B6802BF7368715BE4D8C44AF "单击放大")
   * **Native Leaks泳道**：26.0.0版本新增，用于标记内存泄漏点，不包括纯系统栈泄漏点和无调用栈泄漏点。默认不展示该泳道，如需录制，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/yuZ0St5_RPOm9PyeP_IsCg/zh-cn_image_0000002821742893.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3A888E2D843784C8BDA5D36CF6D7E2338D837BA2CB7576C2771730048893E00 "单击放大")图标，勾选Native Leaks泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     **说明** 

     + 泳道录制时可选的设置项具体请参考[All Heap & Anonymous VM泳...](ide-insight-session-allocations-memory.md#li1060214731415)。
     + 设备系统要求：API 26.0.0及以上版本。
     + 26.0.0版本，Native Leaks泳道录制时，不支持开启设置中的Statistics Mode（统计模式）和Local Handle。在录制该泳道前，需要单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/t0HqF232RniPYcmtOFOjgA/zh-cn_image_0000002793022958.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=67B5293DA02A0D2C38B0C6D8F5CFA07E2C38BD50F99AF53FEEDF3F140C60E01A "单击放大")按钮关闭Statistics Mode和Local Handle，否则影响正常录制。从26.0.1版本开始，Native Leaks泳道录制时，支持开启设置中的Statistics Mode（统计模式）。
     + 26.0.1版本开始，支持将Native Leaks泳道会话数据的导入导出。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/fFwC29dCQwiv7wpLsa-Htw/zh-cn_image_0000002821822889.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B019AA2DFD9B2F9F0BC89DCED1EFB1907C85AF225EA183165BDF1AA74CE5145 "单击放大")
3. 在目标泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，查看此时间段内指定类型的内存分析统计信息。
   * **Memory泳道：**
     + **Statistics**区域：26.0.0版本新增，用于显示当前框选时间段内的虚拟内存区域数量的最小值（VMA Count Min）、虚拟内存区域数量的最大值（VMA Count Max）、虚拟内存区域数量的平均值（VMA Count Avg）、PSS内存最小值（PSS Min）、PSS内存最大值（PSS Max）、PSS内存平均值（PSS Avg），以及共享脏内存平均值（Shared Dirty Avg）、共享干净内存平均值（Shared Clean Avg）、私有脏内存平均值（Private Dirty Avg）、私有干净内存平均值（Private Clean Avg）、Swap内存平均值（Swap Avg）等。
     + **Details**区域：显示当前框选时间段内各采样点的应用内存PSS总和，以及各种内存页面状态的内存占用总和。包括时间戳、PSS内存大小、共享脏内存大小、共享干净内存大小、私有脏内存大小、私有干净内存大小、Swap内存大小、Swap PSS内存大小、VMA数量等。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/gVpi_MraT-eKMy2TvHKpsA/zh-cn_image_0000002793022934.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=1673D94D9D82B95C45FA7AE3FBA7982856E0F29CAD9961AAAC77F02BF9EA0590 "单击放大")
   * **Memory****子泳道**：**Details**区域中显示该泳道所代表的内存类型的框选时间段内各采样点的PSS总和以及各种内存页面状态的实际占用情况。

     从26.0.1版本开始，FilePage Other、.so、.ttf、.hap类型子泳道的**Details**区域中新增Path列，用于显示各采样点PSS占比最大的文件路径。选中采样点，右侧**Path List**列表按PSS占比降序显示文件路径，最多显示10条，占比为0的文件路径不显示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/jwq1vHROTUmz3dvKMhybkQ/zh-cn_image_0000002793022966.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=E17F661879A9BF1D4F593A980500338FD517C50FFAF6008B4D4509B8A56764F9 "单击放大")
   * **ArkTS Allocation泳道**：

     主泳道：显示被选择进程所使用的所有ArkTS内存总和，框选后展示此时段内录制到的所有方舟实例的对象分配信息。

     子泳道：显示当前框选时段内运行对象的内存使用情况，包括层级、对象自身内存大小、对象关联内存大小等。

     Details区域中带![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/QSIv5z-1SUaklTJ1UYrXPw/zh-cn_image_0000002793022954.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B2918D61C01008D06C1258ADDC4C90D16988C65A0FEC7EFDE24359AB31759C3 "单击放大")标识的对象，表示其可以通过窗口访问。每个时段内已经释放的内存标记为灰色，未释放的内存标记为绿色。

     **说明** 

     该泳道即将下线，推荐使用[Snapshot模板](ide-snapshot-basic-operations.md)分析ArkTS内存泄漏。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/sTt3Ij0MTB258l_gFDSQAg/zh-cn_image_0000002793022972.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FF94FFF6FE40903A529103468D7FE052E22DF4F40101D44C8055C1B43510DFD "单击放大")
   * **ArkTS Snapshot泳道**：在**Statistics**区域中点击任一对象后，右侧More区域**Native List**区域将展示引用该实例对象的Native堆栈信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/TRrkpzImT46rAzqLlHv2sQ/zh-cn_image_0000002792863028.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=837D45389356F2406C7584F95DD760F6CC1FED4779DDC3CFBC407D76DF61AADB "单击放大")
   * **All Heap & Anonymous VM或All Heap或All Anonymous VM或System Resources或Graphic Memory泳道**：框选子泳道后显示具体的内存分配，包括静态统计数据、分配栈等。
     + **Statistics**区域：显示该段时间内的静态分配情况，包括分配方式、总分配内存大小、总分配次数、尚未释放的内存大小、尚未释放次数、已释放的内存大小、已释放次数。点击任意对象上的跳转按钮，可跳转至此类对象的详细占用/分配信息。统计模式下不支持跳转。

       **说明** 

       - 在System Resources子泳道的Statistics区域中不提供内存大小数据。
     + **Call Trees**区域：显示线程的内存分配栈情况，包括函数地址或符号、分配大小、占比以及函数栈帧的类别、so库的构建ID（Build ID）等。

       **说明** 

       - System Resources子泳道的Call Trees区域中不提供分配大小数据。
       - 从26.0.0版本开始，支持展示so库的构建ID（Build ID）。
       - 26.0.0以下版本，当未开启统计模式（Statistics Mode），且录制ArkTS Snapshot泳道时，框选All Heap & Anonymous VM/All Heap/Native Heap子泳道，单击任一行栈帧，More区域显示经过该栈帧的分配内存最大的调用栈和ArkTS对象列表（ArkTS Object List）。否则，单击任一行栈帧，More区域显示经过该栈帧的分配内存最大的调用栈。

         26.0.0及以上版本，无论是否开启统计模式，录制ArkTS Snapshot泳道，框选All Heap & Anonymous VM/All Heap/Native Heap子泳道，单击任一行栈帧，More区域都会显示经过该栈帧的分配内存最大的调用栈和ArkTS对象列表（ArkTS Object List）。

       点击**ArkTS Object List**列表中的跳转按钮，跳转到ArkTS Snapshot泳道中的目标对象节点。

       从26.0.0版本开始，点击右侧More区域中**Heaviest Stack**列表左侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/haHYBWmfSPqv86usjX5LOA/zh-cn_image_0000002792862992.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=135FA7A9F9150CE38D143BF8EC45BF9DEE560BA30BAF55343385E3DC790CD771 "单击放大")按钮，将Heaviest Stack列表中的数据导出到本地进行保存。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/KY2a1H9pQzO_70Ekm9apEg/zh-cn_image_0000002793022944.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F8F580571DC0F0F896F6BD269B3AC69CF8A48B78BFD86AA2F5A7E1E228BA210 "单击放大")
     + **Allocations List**区域：显示内存分配的详细信息，包括内存块起始地址、时间戳、当前活动状态、大小、调用的库、调用库的具体函数、事件类型（与Statistics区域的分配方式对应）等。选择任一对象，右侧会展示与该对象相关的所有库和调用者。

       **说明** 

       - System Resources子泳道的Allocations List区域中不提供内存块起始地址、大小。
       - 统计模式（Statistics Mode）开启后，不存在Allocations List信息。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/xehx2WGrSjiTs5dvhw96dw/zh-cn_image_0000002821822919.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E713E11C47E42C273D91B4ECAA955D7864FF27EA9D50B560918F5F0E38F72F0 "单击放大")
   * **Native Leaks泳道**：框选或点选泄漏点后展示泄漏点的数据，包括Native泄漏对象名称、聚类后的总数、聚类后的总内存大小、单行栈帧的类型、内存分配栈等。

     **说明** 

     + 统计模式（Statistics Mode）开启后，Symbol Name不提供线程名信息。

     从26.0.1版本开始，点击Detail区域左侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/01pKrLknQ6-fBskdcm0XxA/zh-cn_image_0000002793023002.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D104AA0BEDAB989BEF0B1BCEA27DFCEC1377C7F7383F3A305896D762CC974D8 "单击放大")按钮，可将Native Leaks详细数据导出到本地进行保存。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/Wf80_KtkTLGCUXHmjmjVcw/zh-cn_image_0000002821822937.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A5920258CF2E41D1D56B45D97F6E5B38195B2379D663C647E73194BD3814BDE "单击放大")
4. （可选）根据分析结果，双击可能存在问题的调用栈，跳转至相关代码。开发者可根据实际需要进行优化。

   **说明** 

   Release应用暂不支持跳转到用户侧Native代码。

### DevEco Studio 6.1.0 Beta1以下版本

在设备连接完成后，可按照如下方法查看内存分析结果：

1. 构建应用前请参考[模块级build-profile.json5文件](ide-hvigor-build-profile.md)，增加strip字段并赋值为false（strip：是否移除当前模块.so文件中的符号表、调试信息，配置为false代表不移除）。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称，因此请按照下图进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/-O2VMQfKQBiyO75UtN1cQw/zh-cn_image_0000002793022938.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA342E32DAA5AC3F66449AF1B17A90CC4D8406EA1A4DFE335D0541F59C060C20 "单击放大")
2. 创建Allocation分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](deep-recording.md)，或在会话区选择**Open File**，导入历史数据。在录制前单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/dE7lTB81RqaArcpr_AgW9A/zh-cn_image_0000002821822933.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD02C85C50F4A962098802F66CD927BEEA5F216712C53F1DBD1E5D7D8578CFC4 "单击放大")指定要录制的泳道。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/9gjS0aqjRCCJbA-sm2JC0w/zh-cn_image_0000002793022982.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EAE0152D7E07BF4D309920AEAE8A4D142671F75F365D2704A9865904D4F0E4D "单击放大")

   **说明** 

   * 在任务分析窗口，可以通过“Ctrl+鼠标滚轮”缩放时间轴，通过“Shift+鼠标滚轮”左右移动时间轴。或使用快捷键W/S放大或缩小时间轴，使用A键/D键可以左右移动时间轴。
   * 将鼠标悬停在泳道任意位置，可以通过M键添加单点时间标签。
   * 鼠标框选要关注的时间段，可以通过“Shift+M”添加时间段时间标签。
   * 在任务分析窗口，可以通过“Ctrl+, ”向前选中单点时间标签，通过“Ctrl+. ”向后选中单点时间标签。
   * 在任务分析窗口，可以通过“Ctrl+[ ”向前选中时间段时间标签，通过“Ctrl+]”向后选中时间段时间标签。
   * Allocation分析支持离线符号解析能力，请参见[离线符号解析](ide-insight-session-time.md#section186881175012)。
   * 在任务录制过程中，单击分析窗口左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/nPeEcM4iQXq72ELCTMvNDA/zh-cn_image_0000002821822913.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B62760354EE5AAD744392D13913836E6055336CADDC635442D5168063D6B734 "单击放大")可启动内存回收机制。
   * 当方舟虚拟机的调优对象的某个程序/进程占用的部分内存空间在后续的操作中不再被该对象访问时，内存回收机制会自动将这部分空间归还给系统，降低程序错误概率，减少不必要的内存损耗。

   * **Memory泳道**：显示当前进程的物理内存使用情况，其度量方式包含：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/2O0E-vOtRRu50toMVCA3oQ/zh-cn_image_0000002821742887.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BD5EB0E3F739DB9D305D198BCAB7C62F757E12FF7FE94F5B45DC0F17A1DE89C) PSS：进程独占内存和按比例分配共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/U3jVvQJ6R1WJhnhSl5GUYw/zh-cn_image_0000002821822927.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1DB5EBA0A53C385215F8D53B91D7201988340E281452650FA59DE6C35DBFDDB) RSS：进程独占内存和相关共享库占用内存之和。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/thU7bUnmShGL4GcOyTqwRw/zh-cn_image_0000002821742931.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C4F52BDD54F60B69358B35CD1C7A3E49D5228419102781B5F4737511701B3D4) USS：进程独占内存。

     默认只显示PSS的统计图，如需要查看USS或RSS，需要在Memory泳道的右上角点选相关数据类型。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/PU7et6mLSSaP0_LQbmSOHg/zh-cn_image_0000002793022968.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9AF3998FF5A4579BB478DCEFC5808CD0E9A6B2C7B6AAFA53CB561147614E65D)

     展开Memory泳道，子泳道展示的是按照内存类型将进程PSS值拆分开的各个维度的内存信息，类型包含ArkTS Heap/Native Heap/GL/Graph/Guard/AnonPage Other/FilePage Other/Dev/Stack/.hap/.so/.ttf。默认展示其中的五个子泳道，如要显示其他子泳道，可以点击主泳道的options标签并勾选其他泳道来查看。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/wE3RfkLdQNeTYeGiAQJG6Q/zh-cn_image_0000002793022950.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=466F9CC82327DF24CE0F332C4F2C1833D200D041FF21605DD36F747969760545 "单击放大")

     | 子泳道 | 说明 |
     | --- | --- |
     | ArkTS Heap | ArkTS堆的内存占用。 |
     | Native Heap | Native层（主要是应用依赖的so库的C/C++代码）使用new/malloc分配的堆内存。 |
     | GL | 包括应用和RS，应用为纹理内存，RS为纹理和图形渲染内存。 |
     | Graph | 该进程按去重规则统计的dma内存占用，包括直接通过接口申请的dma buffer和通过allocator\_host申请的dma buffer。 |
     | Guard | 保护段所占内存。 |
     | AnonPage Other | 其他所有匿名页所占内存（非heap、anon:native\_heap、anon:ArkTS heap开头的匿名页）。 |
     | FilePage Other | 其它映射到文件页但不能被归类到.so/.db/.ttf类型的内存占用。 |
     | Dev | 进程加载的以/dev开头的文件所占内存。 |
     | Stack | 栈内存。 |
     | .hap | 进程加载的.hap文件所占内存。 |
     | .so | 进程加载的.so动态库所占内存。 |
     | .ttf | 进程加载的.ttf字体文件所占内存。 |
   * **ArkTS Allocation泳道**：显示方舟虚拟机上的内存分配信息。该泳道默认不展示，如需录制该泳道数据，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/rdSVdXjKRe2LnjJZzvGCcQ/zh-cn_image_0000002793022978.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0642BBA6124ADE36ADE71491770547FDABFB2B1467B74301A1D301339C2F2B5 "单击放大")图标，勾选ArkTS Allocation泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。该泳道即将下线，推荐使用Snapshot模板分析ArkTS内存泄漏。

     **说明** 

     由于较大的性能开销可能导致卡顿/卡死问题，暂不支持同时录制ArkTS Allocation和Native Allocation两条泳道，以及ArkTS Allocation和Graphic Memory两条泳道。
   * **Native Allocation泳道**：显示具体的Native内存分配情况，包括静态统计数据、分配栈、每层函数栈消耗的Native内存等信息。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/AcoXS7OHTl-phsDJgQJLKQ/zh-cn_image_0000002792863026.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEDAAA12174B079BA58DE6050A00EAA7BDEF1221352F2B691A2642B0BD3A9F1E "单击放大")按钮，可以设置是否为统计模式、统计间隔、最小跟踪内存、回栈模式、JS回栈、JS回栈深度和Native回栈深度。

     | 配置项 | 说明 |
     | --- | --- |
     | Statistics Mode | 该项配置代表是否开启统计模式采集数据，默认开启。开启后，数据会每隔Sampling Interval中设置的时间从设备端汇总并返回。关闭后，处于非统计模式，每次内存分配后数据会实时从设备端返回。 |
     | Sampling Interval | 统计时间间隔。仅在统计模式下需要设置，可设置范围为1s~3600s，默认为10s。 |
     | Native Allocation Filter Size | 最小跟踪内存，该参数表示最小抓取的内存大小。可配置范围为0-65535Bytes，默认为1024Bytes。 |
     | Backtrace Mode | 内存分配栈回栈模式。当前提供FP和DWARF两种回栈模式。FP回栈是通过帧指针（FP寄存器）链接栈帧，直接遍历调用链。DWARF回栈是基于编译器生成的DWARF调试信息进行栈回溯。默认FP回栈。FP回栈性能更好，但在某些特定场景下（例如so的编译参数控制），FP回栈可能失效，此时可选择DWARF回栈尝试。 |
     | Record JS Stack | 是否开启JS回栈。开启后，系统回栈时会自动从Native向JS层回栈，完成Native到JS的栈缝合，适合ArkTS/JS代码调用Native的场景。 |
     | JS Backtrace Depth | JS回栈深度。可配置范围为1-128，默认10层。 |
     | Native Backtrace Depth | Native回栈深度。可配置范围为5-100，默认10层。 |
     | Backtrace Stack | 回栈深度。仅当Backtrace Mode选择为DWARF模式的情况下存在，其层数代表着JS与Native的共同回栈深度。可配置范围为5-100，默认20层。 |

     **说明** 

     + 设置的最小跟踪内存数值越小、回栈深度越大，可能会导致DevEco Profiler卡顿。请根据应用实际的调测情况进行合理设置。
     + 统计模式用于不关注单次分配、关注应用较长时间的内存变化情况的场景，将指定的采样间隔内的数据做合并统计，以达到降低处理数据量，提高录制效率和时长的目的。设置的Sampling Interval为近似值，即尽可能地在接近这个时间内做统计汇总，存在一定的偏差，偏差不超过1s，偏差不会对内存分配的正确性产生影响。
     + 使用统计模式时，录制的结束时间需要是Sampling Interval即采样周期的整数倍，例如当采样周期是10s时，停止录制时间建议在11s+/21s+，以此类推，留出余量给系统做数据处理与传输。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/1OJK1AHxQd-UWjmKvi-BCA/zh-cn_image_0000002821822887.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=037C93D61DF0DDCB0A48724BF19C41EF877FC6E17128B2AC98A25101032570E0 "单击放大")
   * **Graphic Memory泳道**：DevEco Studio 6.0.2 Beta1版本新增，显示图形渲染相关的内存分配情况。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

     展开主泳道，包括Vulkan、OpenGL ES、OpenCL三条子泳道。其中Vulkan子泳道对应GPU\_VK类型的内存分配数据，OpenGL ES子泳道对应GPU\_GLES类型的内存分配数据，OpenCL子泳道对应GPU\_CL类型的内存分配数据。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/zemCDTv-QBiclWZ9rupLqA/zh-cn_image_0000002792862988.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=7260BEA28D14A3200D1B7FAD2492CB51782561DB6DE1441F20D120CDDDD44B73 "单击放大")
3. 在目标泳道上长按鼠标左键并拖拽，框选要展示分析的时间段，Details区域中显示此时间段内指定类型的内存分析统计信息。
   * **Memory泳道**：
     + 主泳道的详情区域显示当前框选时间段内各采样点的应用内存PSS总和，以及各种内存页面状态的内存占用总和。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/qrZS01viRpKP69EXJ1gcnQ/zh-cn_image_0000002821742937.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=75101D19EF6BE7BD8A2836D811AB73E279578D72B21F4F466F25A6C3AB8EBD4F "单击放大")
     + 子泳道的详情区域显示该泳道所代表的内存类型的框选时间段内各采样点的PSS总和以及各种内存页面状态的实际占用情况。

       **须知** 

       Graph字段统计方式为：计算/proc/process\_dmabuf\_info节点下该进程使用的内存大小。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/IjQLGdLdSBqbLBKKeAeqtw/zh-cn_image_0000002792863032.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=231ED4C99E6AC51C0961E5CF3A8962D9C007737CFBD40E59EC6EE01C1143AD50 "单击放大")
   * **ArkTS Allocation泳道**：显示被选择进程所使用的所有ArkTS内存总和，框选后展示此时段内录制到的所有方舟实例的对象分配信息。框选子泳道后显示当前框选时段内运行对象的内存使用情况，包括层级、对象自身内存大小、对象关联内存大小等。该泳道即将下线，推荐使用Snapshot模板分析ArkTS内存泄漏。

     “Details”区域中带![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/cITF69HRTpmQggu0DAq_dQ/zh-cn_image_0000002792862984.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=23290BDD40F31E3089AF9BB12480854066D012CC34CF4D18E771CF7BF6413029 "单击放大")标识的对象，表示其可以通过窗口访问。每个时段内已经释放的内存标记为灰色，未释放的内存标记为绿色。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/GNCAXzfkR1qjov7QLjHPcQ/zh-cn_image_0000002792863010.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=77006229FE80A491FAEAAFAAD0CA794471A7F7D5F48FAA175DD56118AF9C4BBB "单击放大")
   * **Native Allocation或Graphic Memory泳道**：框选子泳道后显示具体的内存分配，包括静态统计数据、分配栈等。
     + Statistics区域中显示该段时间内的静态分配情况，包括分配方式（Malloc或Mmap）、总分配内存大小、总分配次数、尚未释放的内存大小、尚未释放次数、已释放的内存大小、已释放次数。

       点击任意对象上的跳转按钮，可跳转至此类对象的详细占用/分配信息。当前统计模式下不支持跳转。
     + Call Trees区域显示线程的内存分配栈情况，包括函数地址或符号、分配大小、占比以及函数栈帧的类别等。单击任一行栈帧，“More”区域将显示经过该栈帧的分配内存最大的调用栈。
     + Allocations List显示内存分配的详细信息，包括内存块起始地址、时间戳、当前活动状态、大小、调用的库、调用库的具体函数、事件类型（与Statistics区域的分配方式对应）等。

       **说明** 

       统计模式（Statistics Mode）开启后，不存在Allocations List信息。

       选择任一对象，右侧会展示与该对象相关的所有库和调用者。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/bZGJ-cfuSkO7c3g6ayHwkw/zh-cn_image_0000002821822929.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=53D767DF4DC72878C96C6F4C76F2E35731243CC0FCE99AFFE100057E7C17CDCC "单击放大")
4. （可选）根据分析结果，双击可能存在问题的调用栈，跳转至相关代码。开发者可根据实际需要进行优化。

   **说明** 

   Release应用暂不支持跳转到用户侧Native代码。
