---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-operation-and-services
title: 运维分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 发布应用 > 运维分析
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:26+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:61b5869596642b43fc9016283377cb95c1c643cf1b53dce7e1580190c0c7eba7
---

DevEco Studio支持对已发布上架的应用在使用过程中出现的崩溃、应用冻屏、OOM、资源泄漏等问题进行定位分析，以及查看崩溃、卡顿、丢帧、能耗等异常问题的趋势和分布情况。

## 使用约束

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 页面布局

在DevEco Studio菜单栏点击**View > Tool Windows > Operation Analyzer**，进入运维服务页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/WWVb2U5WTH-Q1TLBvvaolw/zh-cn_image_0000002821743765.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=846E059095F8FABA8216FBC2BA312C092E96819F2225AE6BA1ACBD151138BF76)

点击**Add account**按钮，登录华为账号并授权后，可以查看当前账号下应用异常情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/inDG1YGxTAOS-fz_pDik8g/zh-cn_image_0000002821743737.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=78BE2F66CAC1CB1B0C5BB6505BCEF874D3DD8F992FE6B2BD6B1BC1CF1F33CA0F)

当前页面共分为两个部分。页面左侧为菜单栏，右侧为数据内容展示区：

1. 菜单栏：
   1. 1号区域：可选择当前账号下存在的应用。
   2. 2号区域：Reports区域展示Crash，OOM，APP Freeze，Resource Leak数据详情，用于定位具体问题。
   3. 3号区域：Metrics区域展示Crash，Frame Loss，Launch，Battery Usage异常数据的变化趋势**。**
2. 内容展示区顶部可选择配置项包含：
   1. 时间：通过时间维度过滤当天到最近一个月的异常情况和数据。
   2. 应用版本：当前存在异常数据的应用版本。
   3. 系统版本：当前存在异常数据的系统版本。
   4. 设备类型：展示当前应用支持的设备类型。
   5. 手机型号：当前存在异常数据的手机型号。
   6. 发布类型：当前系统的发布类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/E4x2B-m0Sqe4R5QwBsdsbw/zh-cn_image_0000002821823743.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBBEB8BD250D8D6D3C945F5FC2245EF2F0BA101D31BF381AD91C1436157592EB)

## Reports

### Crash分析

**26.0.0及以上版本**

展示崩溃详情。Stack Info页签展示崩溃的堆栈日志信息，支持堆栈还原，并可跳转到具体的代码行查找问题。Context Data页签展示崩溃的现场数据。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示崩溃问题列表。
* 2号区域：从上到下，从左到右依次显示问题特征id、故障指纹、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过故障指纹搜索具体的某个崩溃事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看崩溃发生的分布情况，下半部分显示该崩溃事件的可能原因和最佳实践链接。
* 7号区域：展示崩溃事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/hBtkAEN1Q42FKCCyAKVo6Q/zh-cn_image_0000002821743769.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AD3F71B97873E07ADB8742DCAE3BBC714D6AB5BEE2F0EEAFF7CB19603146DEE)

* **Stack Info**：展示崩溃的堆栈日志信息，支持堆栈还原，并可跳转到具体的代码行查找问题。
  + **Raw Stack**：展示崩溃的原始堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/gFdFCPE5TxCvOdLpZAqlKw/zh-cn_image_0000002792863826.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F5C56400AEADCF68B9FECA59766F5B8A91BCEB285C6BCD355C2A502D1DB4623)
  + **Symbolicated Stack**：展示还原后的堆栈信息，堆栈还原需要先关联本地符号表或将符号表上传到云端进行解析，上传后符号表信息会在**Symbol Table**页签中显示。关联本地符号表或上传到云端成功解析还原后，如下图所示：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/flk62kSzRSOb_2qdltV5zQ/zh-cn_image_0000002793023796.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=3783E95E204C34111C8347BDB1FC1435873FA9E3F11C0A2B0A8FD4C2DCB0146C)

    堆栈还原后，点击右上角的**Select related project**，关联堆栈对应的工程，即可通过堆栈中的超链接跳转到对应的源码。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/Ihs96Q0nRfm2P5EJn-UIOg/zh-cn_image_0000002792863836.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=6911A68F768D2F1C4E62231B5655D173C746435EADF7C196D7497886CB38FA19)
* **Context Data**：崩溃的现场数据，展示栈地址空间、寄存器信息、FD信息、页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/mUF4-2jhRF-dPUmw17VV_A/zh-cn_image_0000002821823753.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B949C5E256C17E09E14ABAA389E2D730FF41D59342F7E67FFC037B35E1B6AB7)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/1jI1xG9tSpa1vg9WeN6bcw/zh-cn_image_0000002821743767.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=54B67EE07B0ED9427CE97E7C4C393B7A9857B3B8AA4C040C2AE02A60FC0D9957)

**26.0.0以下版本**

展示崩溃详情。Stack页签支持混淆的代码还原，并可跳转到具体的代码行查找问题。System load页签展示崩溃的CPU和内存信息。FaultLog页签展示崩溃的故障日志信息，添加符号表后支持还原日志的堆栈。

* 1号区域：展示崩溃问题列表。
* 2号区域：通过tab切换展示堆栈、系统内存的具体信息、故障日志信息。
* 3号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 4号区域：符号表配置按钮。点击按钮将当前选中的堆栈还原为原始代码，选中带有路径的代码行，然后可以点击最右侧的**Open in project**按钮跳转到应用中问题所在位置。
* 5号区域：展示当前设备信息。
* 6号区域：可以切换不同设备型号及时间段查看崩溃发生的分布情况。
* 7号区域：展示崩溃日志的CPU以及内存信息。该功能从DevEco Studio 5.1.0 Release版本开始支持。
* 8号区域：展示故障日志的所有信息。支持[上传符号表](ide-publish-app.md#section4486164416341)后将现有堆栈信息还原为源码的堆栈。该功能从DevEco Studio 5.1.0 Release版本开始支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/IGiGuNjWT9WVrbUBbttSSA/zh-cn_image_0000002792863846.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=195B1E3CFCD9C571463B7E6DA27BB444931564387E372EA04F6725162ED34E1C)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/3YY1dzWKRkmCJGmvrFUnpg/zh-cn_image_0000002793023798.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=728B05B1D41E2DB65C6CC67B0CF6F8115753117AF03C4383D05528F5E09C4846)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/3cqun4wxTp-EdOKQET7yPQ/zh-cn_image_0000002821743755.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C00862645A46D1E74DD362F931FB90D5CD78DAA68D44FD62CF91B7572C101DF)

### OOM分析

从26.0.0版本开始新增OOM，展示内存溢出详情。Stack Info页签展示内存溢出的堆栈日志信息，支持堆栈还原，并可跳转到具体的代码行查找问题。Context Data页签展示内存溢出的现场数据。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示内存泄漏问题列表。
* 2号区域：从上到下，从左到右依次显示问题特征id、故障指纹、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过故障指纹搜索具体的某个内存泄漏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看内存溢出发生的分布情况，下半部分显示该内存溢出事件的可能原因。
* 7号区域：展示内存泄漏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/b-Xz_bW0QOqnvPuM-0vMYg/zh-cn_image_0000002792863842.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=9883E997AEA6BE6F1D8BC165FA7EA4C7F8BB33DBEA9772D63877DE72AE0DF16E)

* **Stack Info**：展示内存泄漏事件的堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。支持堆栈还原，并可跳转到具体的代码行查找问题，具体操作方式请参考[Crash堆栈还原](ide-operation-and-services.md#li37692225178)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/M_2zoV_NQmarFBpkWv6yuA/zh-cn_image_0000002821743761.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C8DF91D9ED92C9FF474C3F5DD8100D2C2F255354D5D669B6DBFC17A7CF61481)

* **Context Data**：内存溢出的现场数据，展示页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/8atI2occQyqy0cF6a95CXQ/zh-cn_image_0000002793023816.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=9126B3A4F179C45EBEDDA57D59C718E7BDA30F3BEA34DD23B56B341BFB09D312)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/VkhCfIqcR42xNtsK_0ry6g/zh-cn_image_0000002792863866.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=A39D5C8EBDAF8E53B06E3B1B493D5792D45F2D8866F91B1ECCB96987950020B4)

### APP Freeze分析

从26.0.0版本开始新增APP Freeze，展示应用冻屏详情。Evidence Chain页签展示应用冻屏的证据链信息，包括3s和6s的主线程堆栈信息。Context Data页签展示应用冻屏的现场数据。Sampled Stack Logs页签展示采样栈的原始和还原堆栈。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示应用冻屏问题列表，支持按功能列表和耗时函数筛选排序。
* 2号区域：从上到下，从左到右依次显示问题特征id、故障指纹、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过故障指纹搜索具体的某个应用冻屏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看应用冻屏发生的分布情况，下半部分显示该应用冻屏事件的可能原因。
* 7号区域：展示应用冻屏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/JQi8PT-0QlKGlFahi6_lAQ/zh-cn_image_0000002821743731.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=38229FB41A3B8AF9C9E2A46151DD65724AECB2A58B0C38A72A9142B3D5540236)

不同的冻屏类型对应的详情页存在差异，此处以THREAD\_BLOCK\_6S为例。

* **Evidence Chain**：展示该应用冻屏事件的证据链信息，包括3s和6s的主线程堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/EeJtxUWtRRaG8lbYr0ezbQ/zh-cn_image_0000002821823763.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3304255497194C59788F4242FA3D8C8831E1B91C692EDD33917CC8E589FA635)
* **Context Data**：展示该应用冻屏事件的现场数据信息，包括堆栈信息（原始堆栈和还原堆栈，堆栈还原方法请参考[Crash堆栈还原](ide-operation-and-services.md#li37692225178)）、CPU信息、内存信息、热档位信息、页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/TjBCcHLxQSWv4f9meI4iQQ/zh-cn_image_0000002792863852.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8E0CC1D95783C0DC10154D85DF3070EB254B44040C368B1295ADA1D7E4C3BA7)
* **Sampled Stack Logs**：展示该应用冻屏事件的采样栈日志信息，包括原始堆栈和还原堆栈。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/AKAi186kQ--fnHYwcBFEjA/zh-cn_image_0000002821823739.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AD9CB72A712AF7EF54CA578FBE7E7F4A2ECB42161EA198903F20CA9C6813A43)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/kM0NsVTrRgud4jv3N5IB5g/zh-cn_image_0000002792863864.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF208EAE3A9F558B6D5528FA2521948EFDF0FD07FECC95FCA8DAD8F0C2E5C051)

### Resource Leak分析

从26.0.0版本开始新增Resource Leak，展示资源泄漏详情。Evidence Chain页签展示资源泄漏的证据链信息，包括主泄漏堆块和次泄漏堆块，每个泄漏堆块下又包含主泄漏方法和次泄漏方法。Context Data页签展示资源泄漏的现场数据。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示资源泄漏问题列表，支持按Top问题和ArkTS泄漏对象聚合筛选排序。
* 2号区域：从上到下，从左到右依次显示问题特征id、灰度任务id、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过灰度任务id搜索具体的某个资源泄漏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看资源泄漏发生的分布情况，下半部分显示该资源泄漏事件的可能原因。
* 7号区域：展示资源泄漏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/27xHboywSrq5PLIirOQDbA/zh-cn_image_0000002792863854.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=D71BEA8A79749F4FF93FBB040CE16DD03F3C508A774B8C5AAF6C1D312C38B93F)

不同的泄漏类型对应的详情页存在差异，此处以RSS\_LEAK为例。

* **Evidence Chain**：展示该资源泄漏事件的证据链信息，包括主泄漏堆块和次泄漏堆块，每个泄漏堆块下又包含主泄漏方法和次泄漏方法。每个泄漏方法下会显示堆栈分配详情、堆栈树分配、火焰树、原始/还原堆栈。

  堆栈分配详情：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/dIwNzXvUTsC4-jI8ZDNPrA/zh-cn_image_0000002793023790.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D03FD8530C20F36BE12BF77267E3064832C4C092F2513599B16964651741312)

  堆栈树分配：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/lmyhyxRaStKg1Idc_x-3eg/zh-cn_image_0000002793023802.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1E459ACAC9583661722ED47C5D45126A39DFFF8D400BD8BA669D8B21F6AA3F3)

  火焰树：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/nsI_XT6tTw2R53BByEtvXQ/zh-cn_image_0000002793023814.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA9063B5E37906D4E65EE8846F8CBEA2C5711D47FAFD1C4DE2B40D074D10F495)

  原始/还原堆栈（堆栈还原方法请参考[Crash堆栈还原](ide-operation-and-services.md#li37692225178)）：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/21hgaiEASQCPdGjo-meiPw/zh-cn_image_0000002792863832.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5683320093AF835F167A1EF29D67B55EE8A56C2C4E6E51909D159F2220889EC)
* **Context Data**：展示该资源泄漏事件的现场数据信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/V4QG-EkjR7ikmYL_eJyyVQ/zh-cn_image_0000002792863862.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=27C9850A43C7BFE9419EE7348D321C2DABC19F18C03D5AEB0E3CBD12F3E40578)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/xOMuwakAR2qT4HY5_8yf9w/zh-cn_image_0000002821823749.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=A52BDAB267EFD8061EEB284972B9C36E25F353A200B24BF452656D84150DC1E2)

## Metrics

### Crash分析

展示应用崩溃次数和崩溃率情况。

1号区域：通过tab页签可切换All，JsError（JavaScript崩溃错误），CppCrash（C++崩溃错误），OOM（内存导致的崩溃），ProcessKill（系统被强制终止），查看不同维度的崩溃次数、崩溃率进行分析。

2号区域：通过柱状图展示不同维度在所有的崩溃异常中的占比。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/HEwf7xiNSEya1hiaB5Xf3g/zh-cn_image_0000002821823737.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=272334057F3510E14EDCEE2FE3A8BA8239127F9DE3DDBF3ECE3D55297EB9364C)

**说明** 

ProcessKill将通过柱状图和饼图联动，点击柱状图，通过饼图展示具体某个时间段的ProcessKill的类型分布。

### Frame Loss分析

对连续丢帧情况进行多维度统计，便于快速定位问题所在位置。

1号区域：丢帧总览是统计最大维度的连续丢帧率。

* <6：连续低于6帧的丢帧率。
* 6-15：连续大于6帧，小于15帧的丢帧率。
* >15：连续大于15帧的连续丢帧率。

2号区域：按照Page，Scenes两个维度展示丢帧异常率TOP N的页面或者场景。点击饼图上的某个区域，将展示具体页面或者场景的连续丢帧率情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/Vn53_79aT0uXnuRtwkKe4g/zh-cn_image_0000002793023808.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D3F1B80025498237794B81DBBE34CD201B591424BA01649570DC940920C037C)

### Launch分析

统计设备启动在不同维度的情况，帮助分析异常问题的分布情况。

1号区域：通过页签可切换查看启动整体耗时（All）、冷启动（Cold Launch）耗时、热启动（Hot Launch）耗时。

2号区域：通过折线图形式展示整体耗时趋势。以下图为例：

* AVG表示当前时间节点下各启动阶段的平均耗时。
* P50表示当前时间节点下，50%的启动阶段耗时低于纵坐标显示的579ms。
* P75表示当前时间节点下，75%的启动阶段耗时低于纵坐标显示的582ms。
* P90表示当前时间节点下，90%的启动阶段耗时低于纵坐标显示的585ms。
* P99表示当前时间节点下，99%的启动阶段耗时低于纵坐标显示的585ms。

柱状图展示耗时异常的上报量（Reported Quantity）。

3号区域：展示各启动阶段的耗时，通过点击阶段名可查看各时间段具体耗时情况。

4号区域：展示启动当前阶段在不同时间段的耗时趋势。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/jnF4XYO1RFqNLng2Q_XB-g/zh-cn_image_0000002793023810.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB76F96B8B9E7C4DBEA100162D5DABC32344E10A24CD2318BDA1CDD61DD5C5DF)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/tiUvQBAxTcu53DpT6xKGnQ/zh-cn_image_0000002821823767.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0B8B8E513FAE8E8B5E73585689B95E749D6561518FBC028C495F894B55A911A)

### Battery Usage分析

用于统计设备的总能耗以及前后台的能耗和耗电时长。

1号区域：能耗概览。通过折线图展示总能耗，前台能耗，后台能耗。

2号区域：展示前台能耗和耗电时长随Top 5设备器件分布情况。

3号区域：展示后台能耗和耗电时长随Top 5设备器件分布情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/Uqn1ZnWlTpOLukUd1ZzxOQ/zh-cn_image_0000002793023806.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6AF4BC05B56DD6D6048519D51D19A1C47D754A0FECED4582DA3A7F200F7AD4E)
