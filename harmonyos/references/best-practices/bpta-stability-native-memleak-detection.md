---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-native-memleak-detection
title: Native内存泄漏问题检测方法
breadcrumb: 最佳实践 > 稳定性 > 稳定性检测 > 开发态稳定性检测 > 资源泄漏类问题检测 > 内存泄漏类问题检测方法 > Native内存泄漏问题检测方法
category: best-practices
scraped_at: 2026-12-16T17:15:25+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:58782c9453d46b4e25d9715673da734cbaf4bbbbaf7c70594d7594b529d48d16
---

## 使用Allocation检测Native内存泄漏

应用在开发过程中，可能会因为API使用错误、变量未及时释放、异常频繁创建/释放内存等情况引发各种内存问题。

DevEco Profiler提供了基础的内存场景分析Allocation，您可以使用Allocation来分析应用或元服务在运行时的内存分配及使用情况，识别和定位内存泄漏、内存抖动以及内存溢出等问题，对应用或元服务的内存使用进行优化。

在设备连接完成后，可按照如下方法查看内存分析结果：

1. 请参考模块级[模块级build-profile.json5文件](../harmonyos-guides/ide-hvigor-build-profile.md)，增加strip字段并赋值为false（false值表示附带调试和符号信息，待发布上线版本建议恢复为true）。采集函数栈解析符号需要附带符号表信息，无符号表信息可能采集不到函数名称，因此请录制模板前按照下图进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/eItCQOZbSS29CVUpdOhahA/zh-cn_image_0000002835663009.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=206A225038C20AAD6FC0E69EC7A3F19D660349AC051E4C48ED1E0FDAD25E2ED3)
2. 创建Allocation分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](../harmonyos-guides/deep-recording.md)，或在会话区选择Open File，导入历史数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/cVdkTKiITf2Hj5ffMy1N5A/zh-cn_image_0000002835943011.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4FED53365BC62A0E4D7635EA600B9C74F3CC73D76CF3FF630A0FCEA8EC44468)

   **说明** 

   * 在任务分析窗口，可以通过“Ctrl+鼠标滚轮”缩放时间轴，通过“Shift+鼠标滚轮”左右移动时间轴。或使用快捷键W/S放大或缩小时间轴，使用A键/D键可以左右移动时间轴。
   * 将鼠标悬停在泳道任意位置，可以通过M键添加单点时间标签。
   * 鼠标框选要关注的时间段，可以通过“Shift+M”添加时间段时间标签。
   * 在任务分析窗口，可以通过“Ctrl+,”向前选中单点时间标签，通过“Ctrl+.”向后选中单点时间标签。
   * 在任务分析窗口，可以通过“Ctrl+[”向前选中时间段时间标签，通过“Ctrl+]”向后选中时间段时间标签。
   * Allocation分析支持离线符号解析能力，请参见[离线符号解析](../harmonyos-guides/ide-insight-session-time.md#section186881175012)。

   Allocation分析任务支持在录制前单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/rjGTqbArSXS6OA7gX30NUg/zh-cn_image_0000002807503018.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B10B533D4575FF9CE36D8B0B5D4CEB1B61C17A752DD0DFC8507274236F92C28)指定要录制的泳道：

   * Memory泳道：显示当前进程的物理内存使用情况，其度量方式包含：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/47b_zZQuTBqFWk6EHJuZ9Q/zh-cn_image_0000002807783010.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2614F1B6986A76F10B9BC92D203D13DCC5195056B972D78CC0D29B860B3BA20)PSS：进程独占内存和按比例分配共享库占用内存之和。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/bkfFb9OlTYuDiMcpY_3NmQ/zh-cn_image_0000002835663011.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=67C68DD9D0F1D8D39B6030FEE111B8B6269ADEDCD60E3043B998CD3B4D4B973B)RSS：进程独占内存和相关共享库占用内存之和。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/hpjVduVaRwem44sQuYpM5w/zh-cn_image_0000002835943013.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9F1E9C1F6EDD9CE5F924E6A552BB207A08D2672B30EBAAA2FACC1AE81A5461E)USS：进程独占内存。

   默认只显示PSS的统计图，如需要查看USS或RSS，需要在Memory泳道的右上角点选相关数据类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/0oeasl7-SMKDqQP3BQf6Xg/zh-cn_image_0000002807503020.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=36AE7F4BCB0718C4128C97A95A19B3DC56088917DCAD75BDCEAB640BB4FD0291)展开Memory泳道，子泳道展示的是按照内存类型将进程PSS值拆分开的各个维度的内存信息，类型包含ArkTS Heap/Native Heap/GL/Graph/Guard/AnonPage Other/FilePage Other/Dev/Stack/.hap/.so/.ttf。默认展示其中的五个子泳道，如要显示其他子泳道，可以点击主泳道的options标签并勾选其他泳道来查看。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/K_JSy29lRgKNoBOgyvQ1lw/zh-cn_image_0000002807783012.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=06AE6AD439890611694409697F442EC1F4E1F84CFA659EB7FAF81C887AE2ECE0)

   **说明** 

   * ArkTS Heap：ArkTS堆的内存占用。
   * Native Heap：Native层（主要是应用依赖的so库的C/C++代码）使用new/malloc分配的堆内存。
   * GL：应用纹理内存，RS：纹理+图形渲染内存。
   * Graph：该进程按去重规则统计的dma内存占用，包括直接通过接口申请的dma buffer和通过allocator\_host申请的dma buffer。
   * Guard：保护段所占内存。
   * AnonPage Other：其他所有匿名页所占内存（非heap、anon:native\_heap、anon:ArkTS heap开头的匿名页）。
   * FilePage Other：其它映射到文件页但不能被归类到.so/.db/.ttf类型的内存占用，比如ashmem内存。
   * Dev：进程加载的以/dev开头的文件所占内存。
   * Stack：栈内存。
   * .hap：进程加载的.hap文件所占内存。
   * .so：进程加载的.so动态库所占内存。
   * .ttf：进程加载的.ttf字体文件所占内存。

   * ArkTS Allocation泳道：显示方舟虚拟机上的内存分配信息。该泳道默认不展示，如需录制该泳道数据，在录制前单击左上角菜单栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/fI9wkoocTDK35svIjxQAhA/zh-cn_image_0000002835663013.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=84B0A3CAA9E44DCF3A1B5EAB8B7699E160A3AE901C5B19CD8A53A5243F478430)图标，勾选ArkTS Allocation泳道。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

   **说明** 

   由于较大的性能开销可能导致卡顿/卡死问题，当前版本仅支持分开录制ArkTS Allocation和Native Allocation两条泳道。

   * Native Allocation泳道：显示具体的Native内存分配情况，包括静态统计数据、分配栈、每层函数栈消耗的Native内存等信息。由于隐私安全政策，已上架应用市场的应用不支持录制此泳道。

   单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/FByIdGsMR9uHCkQgLQK0Rg/zh-cn_image_0000002835943015.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E14A8DE3718F0F7E39450A670F6681D99669EAE524799417220719C59AFF5D6)按钮，可以设置是否为统计模式、统计间隔、最小跟踪内存、回栈模式、JS回栈、JS回栈深度和Native回栈深度。默认采用统计模式，统计间隔只在统计模式下才需要设置，可设置范围为1s~3600s，默认为10s，默认最小跟踪内存为1024Bytes。FP回栈模式下需要设置JS回栈深度和Native回栈深度，DWARF回栈模式下仅需要设置回栈深度。默认Native回栈深度为10层，JS回栈深度可配置范围为0-128，默认10层。设置完成后，在录制期间小于此大小的内存分配将被忽略，最大回栈深度将达到设置的值。

   **说明** 

   * 设置的最小跟踪内存数值越小、回栈深度越大，对应用造成的影响就越大，可能会导致DevEco Profiler卡顿。请根据应用实际的调测情况进行合理设置。
   * 统计模式用于不关注单次分配、关注应用较长时间的内存变化情况的场景，将指定的采样间隔内的数据做合并统计，以达到降低处理数据量，提高录制效率和时长的目的。设置的Sampling Interval为近似值，即尽可能地在接近这个时间内做统计汇总，存在一定的偏差，偏差不超过1s，这个偏差不会对内存分配的正确性产生影响。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/QE7P4tr-ReiCPyGVb3p9OQ/zh-cn_image_0000002807503022.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A78FF036491C6CD5B479A32F1BA2C6CD5593D25C071409113EAEA77A58449F6)

   **说明** 

   * 在任务录制过程中，单击分析窗口左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/4JS-Lv2FQ3Oi9yeaqvsFIA/zh-cn_image_0000002807783014.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=33D0660826FADDEA5702CB039EDBD49DA04AE3A3873AF380A49DFC1A06836871)可启动内存回收机制。
   * 当方舟虚拟机的调优对象的某个程序/进程占用的部分内存空间在后续的操作中不再被该对象访问时，内存回收机制会自动将这部分空间归还给系统，降低程序错误概率，减少不必要的内存损耗。
3. 在目标泳道上长按鼠标左键并拖拽，框选要展示分析的时间段。

   Details区域中显示此时间段内指定类型的内存分析统计信息：

   Memory泳道：

   * 主泳道的详情区域显示当前框选时间段内各采样点的应用内存PSS总和以及各种内存页面状态的内存占用总和。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/SHEsGAS1RzedsvC0S_xmzw/zh-cn_image_0000002835663015.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=A63D4CBA194644DB9EFFD70DC2DC870D5E31425CE0A1FE7BCEC14ACDBF3A1F71)

   * 子泳道的详情区域显示该泳道所代表的内存类型的框选时间段内各采样点的PSS总和以及各种内存页面状态的实际占用情况。

   **注意** 

   Graph字段统计方式为：计算/proc/process\_dmabuf\_info节点下该进程使用的内存大小。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/OIL2cW2fTAu-jkbEaLnjXA/zh-cn_image_0000002835943017.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FBE8C3A8BACDBFE62FEC48E73D6B498310AFEB2BE41CD6B11E486BCB0F5F98A)

   ArkTS Allocation泳道：显示被选择进程所使用的所有ArkTS内存总和，框选后展示此时段内录制到的所有方舟实例的对象分配信息。框选子泳道后显示当前框选时段内运行对象的内存使用情况，包括层级、对象自身内存大小、对象关联内存大小等。

   * “Details”区域中带![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/LwgtWLNJTq6JbPKvpFkULQ/zh-cn_image_0000002807503024.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CF1382606EC5F158FC75C522247C004E3A9C904B6A949085A3279126E73C42F)标识的对象，表示其可以通过窗口访问。每个时段内已释放的内存大小在柱子上置灰，未释放的内存保持绿色。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/blbLXcVxTPGKYzGYFqXY8Q/zh-cn_image_0000002807783016.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=47595D8DF12223D494F75FFCFA3F1D0AA3E43A565416D6BDE7C64C9B2D70AA86)Native Allocation泳道：框选子泳道后显示具体的内存分配，包括静态统计数据、分配栈等。

   * Statistics页签中显示该段时间内的静态分配情况，包括分配方式（Malloc或Mmap）、总分配内存大小、总分配次数、尚未释放的内存大小、尚未释放次数、已释放的内存大小、已释放次数。

     点击任意对象上的跳转按钮，可跳转至此类对象的详细占用/分配信息。当前统计模式下不支持跳转。
   * Call Trees页签显示线程的内存分配栈情况，包括函数地址或符号、分配大小、占比以及函数栈帧的类别等。单击任一行栈帧，“More”区域将显示经过该栈帧的分配内存最大的调用栈。
   * Allocations List显示内存分配的详细信息，包括内存块起始地址、时间戳、当前活动状态、大小、调用的库、调用库的具体函数、事件类型（与Statistics页签的分配方式对应）等。

   **说明** 

   统计模式（Statistics Mode）下不存在Allocations List信息。

   选择任一对象，右侧会展示与该对象相关的所有库和调用者。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/jgL9R39wRWet8YtxP3L-YQ/zh-cn_image_0000002835663017.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB89046C6744585F2BC06C0576D31D0B3696AB3425F25E6FF52E90FBD66AEE7)
4. （可选）根据分析结果，双击可能存在问题的调用栈，跳转至相关代码。开发者可根据实际需要进行优化。

   **说明** 

   当前版本仅支持Debug版本应用跳转到用户侧Native代码。

## 分析数据筛选

Allocation分析过程中提供多种数据筛选方式，方便开发者缩小分析范围，更精确地定位问题所在。

### 通过内存状态筛选

在Allocation分析过程中，对“Native Allocation”泳道的内存状态信息进行过滤，便于开发者定位内存问题。

在“Native Allocation”泳道的“Details”区域左下方的下拉框中，可以选择过滤内存状态：

* All Allocations：详情区域展示当前框选时间段内的所有内存分配信息。
* Created & Existing：详情区域展示当前框选时间段内分配未释放的内存。
* Created & Released：详情区域展示当前框选时间段内分配已释放的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/kknfKyeVSPCJC11Zn2mxcA/zh-cn_image_0000002835943019.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A2758847865528315605EDC07EF375F563091E9E5B30DA95EEA622416ABF593)

### 通过统计方式筛选

在“Native Allocation”泳道的“Statistics”页签中，可以打开“Native Size”选择统计方式以过滤统计数据：

* Native Size：详情区域按照对象的Native内存进行展示。
* Native Library：详情区域按照对象的so库进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/zF1cix6QSZ-OnjGb6GM76A/zh-cn_image_0000002807503026.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=C828E182DED995CC961CC2380445FF7D5712F664150B91C40D0D45B2E989A5A9)

### 通过so库名筛选

在“Native Allocation”泳道的“Allocations List”页签中，可以单击“Click to choose”选择要筛选的so库以过滤出与目标so库相关的数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/RUvad8-XQHOPKJZYWn4IJA/zh-cn_image_0000002807783018.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=E30B659DDA75078FFE6FD447C2A4B1CDDBFD50D05CC0F7E0A135FA4CBAE02177)

### 通过搜索筛选

在**Native Allocation**泳道的页签中， 根据界面提示信息输入需要搜索的项目，可定位到相关内容位置，使用搜索框的<、>按键可依次显示搜索结果的详细内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/qAUJuraaR3O6YDuPlxMrzw/zh-cn_image_0000002835663019.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DF76E81BDEF4FC427C8C8450F935D16AE29BF36CFE609502BC4143E30BABCC1)

### 筛选内存分配堆栈

在Native Allocation泳道的Call Trees页签中，可以通过底部的“Call Trees”和“Constraints”选择框来过筛选和过滤内存分配栈。

Call Trees选择框包含两种过滤条件：

* Separate by Allocated Size：在内存分配栈完全相同的情况下，会按照每次分配栈申请的内存大小将栈分开。
* Hide System Libraries：隐藏内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/wb24h5sSRzubXD39GjtTMA/zh-cn_image_0000002835943021.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=24EC4A63C3289C4D0C9B6D23B714F8C722BEB3EB9914A4DD631B35883FDBE099)

Constraints选择框也包含了两种过滤条件：

* Count：根据指定的内存申请次数过滤内存分配栈信息。
* Bytes：根据指定的内存申请大小过滤内存分配栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/9QRGvK8hTiyy3L6XatNU-g/zh-cn_image_0000002807503028.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B50899699875106009A4C47888E3B523C5BA9CAD3A617B552D5817AA696D5A4)

在Call Trees页签的More区域，单击“Heaviest Stack”旁的隐藏按钮可以单独控制是否显示More区域最大内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/VVfO_eoASz-GZwgcB7KUOQ/zh-cn_image_0000002807783020.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B36347E3B67E6A0171102956305675308013FFBA5C85D762F991484554FA0F5)

在Call Trees页签，可以通过底部的“Flame Chart”切换到火焰图视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/8Uk3yGSwRLOUcSWizDYX6Q/zh-cn_image_0000002835663021.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=94EF7285CF442D62DA0CAA42F53CE0F5743042077AF57FBC6A71F415044B4F56)

### 分析启动内存

应用/元服务在启动过程中对内存资源的占用情况，是开发者较为关心的问题。DevEco Profiler的Allocation分析任务，提供了启动内存分析能力，协助开发者优化启动过程的内存占用。

针对调测应用的当前运行情况，DevEco Profiler对其做如下处理：

* 如选择的是已安装但未启动的应用，在启动该分析任务时，会自动拉起应用，进行数据录制，结束录制后可正常进入解析阶段。
* 如选择的是正在运行的应用，在启动该分析任务时，会先将应用关停，再自动拉起应用，进行数据录制，结束录制后可正常进入解析阶段。

具体操作方法为：在任务列表中单击Allocation任务后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/GWCP234IQImubKhLLYkClA/zh-cn_image_0000002835943023.png?HW-CC-KV=V1&HW-CC-Date=20261216T091525Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA69542E57E5B8165F1642C2FE6187A66F62A1228F84D739BDE9A737CD39C1E0)按钮

在分析结束后，呈现出的数据类型以及相应的处理方法，与非启动过程的分析相同。
