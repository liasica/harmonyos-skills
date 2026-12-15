---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-operation-and-services
title: 运维分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 发布应用 > 运维分析
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:53+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:40f2e31e10e1b9a3eb35f37c25ed07d6203a42ca0aeeb00ff907804b40abefe4
---

DevEco Studio支持对已发布上架的应用在使用过程中出现的崩溃、应用冻屏、OOM、资源泄漏等问题进行定位分析，以及查看崩溃、卡顿、丢帧、能耗等异常问题的趋势和分布情况。

## 使用约束

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 页面布局

在DevEco Studio菜单栏点击**View > Tool Windows > Operation Analyzer**，进入运维服务页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/RN9se-FmQdK7cdb7ucQ51w/zh-cn_image_0000002821743765.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FEDD55F21B61A82CBA8AB11315E63BA17C778E5C0B303765142F62484018313)

点击**Add account**按钮，登录华为账号并授权后，可以查看当前账号下应用异常情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/VGs5vu-aTmeoe9CTW6_cYw/zh-cn_image_0000002821743737.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B048139C2DC04607B113FD8BB54C797013971827235755130D3923E5C318B30)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/_fQzUaNxRRe6JkqJQNyNXw/zh-cn_image_0000002821823743.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=A167EE42B7A8D7B92F5B94D69ED6A70F08E88E6D5EB0B64C99E0BF60549F4B94)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/cOLFkzj8Sda_SuZIuufdow/zh-cn_image_0000002821743769.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=7237721236D6C1524B9291C15824CF7EBC203D7D325BDFAB55AF89382FE86426)

* **Stack Info**：展示崩溃的堆栈日志信息，支持堆栈还原，并可跳转到具体的代码行查找问题。
  + **Raw Stack**：展示崩溃的原始堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/ojGlUxOmTMuQ-ZGRc4xmrA/zh-cn_image_0000002792863826.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=33A1C777BB540AF0067EDECBF74B1FE288862D25A3CC86201CDC116868D96AAB)
  + **Symbolicated Stack**：展示还原后的堆栈信息，堆栈还原需要先关联本地符号表或将符号表上传到云端进行解析，上传后符号表信息会在**Symbol Table**页签中显示。关联本地符号表或上传到云端成功解析还原后，如下图所示：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/1MdjUluzQK-QoAGRRw3N8A/zh-cn_image_0000002793023796.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=B46AE68409AB0B6B5D8D0578B0A797B9686B4F31B32A1D4075DBDAEFD622DA3D)

    堆栈还原后，点击右上角的**Select related project**，关联堆栈对应的工程，即可通过堆栈中的超链接跳转到对应的源码。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/X6rv5OxGQ3iIj_5nvOjzUw/zh-cn_image_0000002792863836.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=063682485F0FB557E4F1AF2AB9EB02E5A2BA15421C10B4FF5C7A4C05557B575C)
* **Context Data**：崩溃的现场数据，展示栈地址空间、寄存器信息、FD信息、页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/4YvoOcFeR6uvi8gCBNz-Uw/zh-cn_image_0000002821823753.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=783B24F8EA805C5F6484722C8BA406713C0A8DDD6CFA61CDEB3AE2C9C1755BC8)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/5Go3ulzGTruexNFQbt8PYg/zh-cn_image_0000002821743767.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B2EE1118B215EF6685C7FEF44D8005BD4DA30D67FAD24F7BBD55F54535D35AE)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/8aYAtVDvRVy5uR4jsl0jDw/zh-cn_image_0000002792863846.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=94103110E59F078DB23C978ACCE1FB6E87D884CE02359E334C37555AF8AEA25D)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/vu8n3PU9Qw-Xh66rWDBbpg/zh-cn_image_0000002793023798.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDD750F2C8C96D3D94C300DD399AA81B43391A6EC590D349D6236431939B9ADB)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/T1pVblPAQVSPUoPOkNcT0A/zh-cn_image_0000002821743755.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=335FE93AC60FA4E7034A13E822CBB8E8A76BE376FEFBC43BECBC41C0DE3F78CD)

### OOM分析

从26.0.0版本开始新增OOM，展示内存溢出详情。Stack Info页签展示内存溢出的堆栈日志信息，支持堆栈还原，并可跳转到具体的代码行查找问题。Context Data页签展示内存溢出的现场数据。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示内存泄漏问题列表。
* 2号区域：从上到下，从左到右依次显示问题特征id、故障指纹、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过故障指纹搜索具体的某个内存泄漏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看内存溢出发生的分布情况，下半部分显示该内存溢出事件的可能原因。
* 7号区域：展示内存泄漏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/67Dabf9xREGh--S9l0iPyA/zh-cn_image_0000002792863842.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E56A74E75E06A195D0B13E4FFF976F7223A48ADDD59D224CA46F96A762CC64B)

* **Stack Info**：展示内存泄漏事件的堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。支持堆栈还原，并可跳转到具体的代码行查找问题，具体操作方式请参考[Crash堆栈还原](ide-operation-and-services.md#li37692225178)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/dM7boyXNQTiTIDo63U04Qw/zh-cn_image_0000002821743761.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=07F4EF900EC70AA7D9B98F0A5295FA99C839EE46A233653656DF639BE310B13D)

* **Context Data**：内存溢出的现场数据，展示页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/d7RVAo5TQZWUi7XXsyji9A/zh-cn_image_0000002793023816.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=2564204C3CBF1E6FCD742F3324C297577016AD590FE8B8DBB768A61F21A7F3F9)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/w53NmmbhSaajxohCuoctbg/zh-cn_image_0000002792863866.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=7423E0F7C52D0B50F6E7AD7451E0ECD2D6E093380EA37FBA3E488423536F53C8)

### APP Freeze分析

从26.0.0版本开始新增APP Freeze，展示应用冻屏详情。Evidence Chain页签展示应用冻屏的证据链信息，包括3s和6s的主线程堆栈信息。Context Data页签展示应用冻屏的现场数据。Sampled Stack Logs页签展示采样栈的原始和还原堆栈。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示应用冻屏问题列表，支持按功能列表和耗时函数筛选排序。
* 2号区域：从上到下，从左到右依次显示问题特征id、故障指纹、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过故障指纹搜索具体的某个应用冻屏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看应用冻屏发生的分布情况，下半部分显示该应用冻屏事件的可能原因。
* 7号区域：展示应用冻屏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/v3YHiVSaRs2BtuIDp0HK5Q/zh-cn_image_0000002821743731.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=794624A047A21E64B3984CFF2DF5D03A3B4F73D94511044AF66847904AF8A762)

不同的冻屏类型对应的详情页存在差异，此处以THREAD\_BLOCK\_6S为例。

* **Evidence Chain**：展示该应用冻屏事件的证据链信息，包括3s和6s的主线程堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/MWXFmyUyTJ2dlI81kxyXrQ/zh-cn_image_0000002821823763.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AFFD60520C32E5B9F2DCE39DB8E7B2F184B40D4FAEBF8E06CF9351B5D3B011C)
* **Context Data**：展示该应用冻屏事件的现场数据信息，包括堆栈信息（原始堆栈和还原堆栈，堆栈还原方法请参考[Crash堆栈还原](ide-operation-and-services.md#li37692225178)）、CPU信息、内存信息、热档位信息、页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/FM04vV-ITDeyjuhgvcwHsA/zh-cn_image_0000002792863852.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=77923B696C36F3F81B6895E50791BB96E879B5D728332895D74D899297E6FD7C)
* **Sampled Stack Logs**：展示该应用冻屏事件的采样栈日志信息，包括原始堆栈和还原堆栈。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/QMtCtrSwTC-tLF5agzfO0A/zh-cn_image_0000002821823739.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=49FB4EAF65FFB413BCF16AA6D10EACC6CDD873211A436E85CA1B7447ED2945C4)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/1Iy0x_kgRjeVChxbt0jJYQ/zh-cn_image_0000002792863864.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=36E05E3328C62E5FD5D48AFFBD94E03FBA5467766DAA4B5FD35118AFAF467D52)

### Resource Leak分析

从26.0.0版本开始新增Resource Leak，展示资源泄漏详情。Evidence Chain页签展示资源泄漏的证据链信息，包括主泄漏堆块和次泄漏堆块，每个泄漏堆块下又包含主泄漏方法和次泄漏方法。Context Data页签展示资源泄漏的现场数据。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示资源泄漏问题列表，支持按Top问题和ArkTS泄漏对象聚合筛选排序。
* 2号区域：从上到下，从左到右依次显示问题特征id、灰度任务id、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过灰度任务id搜索具体的某个资源泄漏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看资源泄漏发生的分布情况，下半部分显示该资源泄漏事件的可能原因。
* 7号区域：展示资源泄漏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/BSQjXtr5RPaDXP9rjv8AUw/zh-cn_image_0000002792863854.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=160DEF01F584304826F459D53AEAF3AC7A4B292A77D58BC40700337D8A80BEDA)

不同的泄漏类型对应的详情页存在差异，此处以RSS\_LEAK为例。

* **Evidence Chain**：展示该资源泄漏事件的证据链信息，包括主泄漏堆块和次泄漏堆块，每个泄漏堆块下又包含主泄漏方法和次泄漏方法。每个泄漏方法下会显示堆栈分配详情、堆栈树分配、火焰树、原始/还原堆栈。

  堆栈分配详情：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/XtDEfGF7Sy6NJsiPWTJyZA/zh-cn_image_0000002793023790.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=714E7A0352F6186AD705D8F4B7ACB164C3681FBF58425D29623FE2EEB79D77ED)

  堆栈树分配：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/l-BFvJOzQCmQWnugypvsaw/zh-cn_image_0000002793023802.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BC1ED7239BDECAFFD779769F2ABE0C560217B5777CD552385C5DE4C5FF21256)

  火焰树：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/m8wi5u8eTmyamzfKWyU_mA/zh-cn_image_0000002793023814.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=C01BEE39AD4E6FA1FAE4316BD3F975BA08A5C96BE66EBAA0EDDA4755E82F416C)

  原始/还原堆栈（堆栈还原方法请参考[Crash堆栈还原](ide-operation-and-services.md#li37692225178)）：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/qzEuKjRpQ6WVzemTbjXaSw/zh-cn_image_0000002792863832.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=051FA00BB05EE00005EB6F65558BD94C2897AFB9689CB723A19D9D16885FDE25)
* **Context Data**：展示该资源泄漏事件的现场数据信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/se7uD52YRzehffKnV215MA/zh-cn_image_0000002792863862.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EBD1EF45B74B074F9BD8A9BE855DBD69817A34BBBEABBE005A3B6CA74789C0F)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/3cvsoeu5Q72M0VyGRhqKDQ/zh-cn_image_0000002821823749.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=1054A33A9780069164BF0F1C17DBD1B01D7E0F209CD865548C5BC8D827338857)

## Metrics

### Crash分析

展示应用崩溃次数和崩溃率情况。

1号区域：通过tab页签可切换All，JsError（JavaScript崩溃错误），CppCrash（C++崩溃错误），OOM（内存导致的崩溃），ProcessKill（系统被强制终止），查看不同维度的崩溃次数、崩溃率进行分析。

2号区域：通过柱状图展示不同维度在所有的崩溃异常中的占比。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/liN4Nl7JSsSSy3IUm5ee0A/zh-cn_image_0000002821823737.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=25879F3C7789BBC2C50283D3F4F717A1AC5650B5877985FFE29B3EB54F282AF9)

**说明** 

ProcessKill将通过柱状图和饼图联动，点击柱状图，通过饼图展示具体某个时间段的ProcessKill的类型分布。

### Frame Loss分析

对连续丢帧情况进行多维度统计，便于快速定位问题所在位置。

1号区域：丢帧总览是统计最大维度的连续丢帧率。

* <6：连续低于6帧的丢帧率。
* 6-15：连续大于6帧，小于15帧的丢帧率。
* >15：连续大于15帧的连续丢帧率。

2号区域：按照Page，Scenes两个维度展示丢帧异常率TOP N的页面或者场景。点击饼图上的某个区域，将展示具体页面或者场景的连续丢帧率情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/LsPbbBZwRpa1sr5ozuXQ_Q/zh-cn_image_0000002793023808.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=855838A0194C645616C72E23447878B934B032BF037979836D27BA9852959CBD)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/kTIxhOK8TkGGa_ZcZicPIg/zh-cn_image_0000002793023810.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=13DC615EB80B9BA1F452473D7EC9806A01BED217EC16388870C7D1586DEF4ADD)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ylod9L7yTJCq7KojZ81Hlw/zh-cn_image_0000002821823767.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=05D52359A912B0BAA071C9E8F859601D5A9F71BAF3146A49F80579E1212DF76F)

### Battery Usage分析

用于统计设备的总能耗以及前后台的能耗和耗电时长。

1号区域：能耗概览。通过折线图展示总能耗，前台能耗，后台能耗。

2号区域：展示前台能耗和耗电时长随Top 5设备器件分布情况。

3号区域：展示后台能耗和耗电时长随Top 5设备器件分布情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/Wpc3Ad19T3-HS3l3zFjfNw/zh-cn_image_0000002793023806.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6324498F45919B3377FB1484A8DF6DC2B7D69F29904A28BAB0441605E828E9A)
