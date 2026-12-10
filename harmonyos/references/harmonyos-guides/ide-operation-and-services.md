---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-operation-and-services
title: 运维分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 发布应用 > 运维分析
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:54+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:3048d6a5402bcffd967fca4d74ed8bc5ac6647fd16a1929be2ce3b3a5680d9c2
---

DevEco Studio支持对已发布上架的应用在使用过程中出现的崩溃、应用冻屏、OOM、资源泄漏等问题进行定位分析，以及查看崩溃、卡顿、丢帧、能耗等异常问题的趋势和分布情况。

## 使用约束

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 页面布局

在DevEco Studio菜单栏点击**View > Tool Windows > Operation Analyzer**，进入运维服务页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/na3TmtVcSE2tmbkwgGNFCQ/zh-cn_image_0000002821743765.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=A557B4C21DEB19731E21421B52363AFA4C4276611A84B548847AA35E60A387E2)

点击**Add account**按钮，登录华为账号并授权后，可以查看当前账号下应用异常情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/jYwnuCWOSSWWhMVzBnmZUg/zh-cn_image_0000002821743737.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=04F4590C227A52651C7E3C5618F88F90E69BE3E4401A87611CBC3FF7654C2F7F)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/spKZaHraSQm8HQCkYrH51Q/zh-cn_image_0000002821823743.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=371207F0C542059EE80D106371E61C3EC2127EF07968A76EA71B887FCD16481E)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/VBNEl2GjQaqK4vWkuWMR0w/zh-cn_image_0000002821743769.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DA353D4886240A1D1EEE67EB270D0DE418DEFA04226D512C3B6AFDCC1C52F52)

* **Stack Info**：展示崩溃的堆栈日志信息，支持堆栈还原，并可跳转到具体的代码行查找问题。
  + **Raw Stack**：展示崩溃的原始堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/WE4m-Wj2SDWxZuCo6s2jdg/zh-cn_image_0000002792863826.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1F9AE11D2CFB632593520B01857F08CE603B169DC51294645E9DAFAA90520FF)
  + **Symbolicated Stack**：展示还原后的堆栈信息，堆栈还原需要先关联本地符号表或将符号表上传到云端进行解析，上传后符号表信息会在**Symbol Table**页签中显示。关联本地符号表或上传到云端成功解析还原后，如下图所示：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/fT4hg9VZSs-C-thjJ0Bx2Q/zh-cn_image_0000002793023796.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D9F5B12EB69993649EB8E4AA040046C5528A858ADF28A4E16B46900BBFBC9CA)

    堆栈还原后，点击右上角的**Select related project**，关联堆栈对应的工程，即可通过堆栈中的超链接跳转到对应的源码。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/fManwXstRdO9j9NJAIDeqw/zh-cn_image_0000002792863836.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B4F2E1CBBEB35750482EF577B9376670B05CEA6AB53F2764FE22D114ABA0FC9)
* **Context Data**：崩溃的现场数据，展示栈地址空间、寄存器信息、FD信息、页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/_u0-F3Y_T-i7gqPxYyEGLg/zh-cn_image_0000002821823753.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=73BBBADB2F017733BD462E9F4DF00816FEA39F0FEECB22A921B2E1A720FFA0C4)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/D05pyKl_STqfzMMHVdBc4Q/zh-cn_image_0000002821743767.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=E04311E944A8C137B6A117F4D2F7200A86E0EAFC0CF31ADE213F76BE379D6554)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/PeKdXrQlQjiDDOw1P-6NiQ/zh-cn_image_0000002792863846.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=1953DFA0CF9A5691BA91254DBDAD210B89B3F9E66C4DD50AA72EF3845D7BE11C)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/z7sp5JX8SaGOYE7Ou3SVJQ/zh-cn_image_0000002793023798.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACDEFCEB327BFC8E6EE1E37521BC11477B6A61AB6E35118D72499304F9DEB309)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/tmXF3NRWSUO_X6CLVC4fjQ/zh-cn_image_0000002821743755.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC86DE500FCE80DB7562A98B286214A180EB8A25A227E5ACCE6ED849B65E003B)

### OOM分析

从26.0.0版本开始新增OOM，展示内存溢出详情。Stack Info页签展示内存溢出的堆栈日志信息，支持堆栈还原，并可跳转到具体的代码行查找问题。Context Data页签展示内存溢出的现场数据。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示内存泄漏问题列表。
* 2号区域：从上到下，从左到右依次显示问题特征id、故障指纹、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过故障指纹搜索具体的某个内存泄漏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看内存溢出发生的分布情况，下半部分显示该内存溢出事件的可能原因。
* 7号区域：展示内存泄漏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/n3ZBgS6XQRuQU1zjBYlGag/zh-cn_image_0000002792863842.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=64682EFBD288097212C72D452D33AFAF83890CF5001B8E788D8EB0060C7B8EF4)

* **Stack Info**：展示内存泄漏事件的堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。支持堆栈还原，并可跳转到具体的代码行查找问题，具体操作方式请参考[Crash堆栈还原](ide-operation-and-services.md#li37692225178)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/fwlh_GFiR_ad4AKIpqOBCg/zh-cn_image_0000002821743761.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E1ECA35D8FAF72B471D755FC6BF2991434450BFE2E158012A0F390266803C2B)

* **Context Data**：内存溢出的现场数据，展示页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/-wqiWEvaRaOpq-kzUPPlMA/zh-cn_image_0000002793023816.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBCD840DB6928EF01976FC03A898F6FB6E639CC5ABB6FA77C7F3731824C84F91)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/SJPbHkLATauKn1pHTKj2PQ/zh-cn_image_0000002792863866.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=7252C2A5253886A3D04C238AD2E0FE1B88795684C868704D950CF9A05431C2B2)

### APP Freeze分析

从26.0.0版本开始新增APP Freeze，展示应用冻屏详情。Evidence Chain页签展示应用冻屏的证据链信息，包括3s和6s的主线程堆栈信息。Context Data页签展示应用冻屏的现场数据。Sampled Stack Logs页签展示采样栈的原始和还原堆栈。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示应用冻屏问题列表，支持按功能列表和耗时函数筛选排序。
* 2号区域：从上到下，从左到右依次显示问题特征id、故障指纹、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过故障指纹搜索具体的某个应用冻屏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看应用冻屏发生的分布情况，下半部分显示该应用冻屏事件的可能原因。
* 7号区域：展示应用冻屏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/zjiU2xDqTbuc0k5LSzvpQg/zh-cn_image_0000002821743731.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5BCC657DB5F5E9C6E54E239D9F145BEEF0D20E6E32B80872FE09CA9336EA511)

不同的冻屏类型对应的详情页存在差异，此处以THREAD\_BLOCK\_6S为例。

* **Evidence Chain**：展示该应用冻屏事件的证据链信息，包括3s和6s的主线程堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/KkHjKMckQwyFpdnYdpW6HQ/zh-cn_image_0000002821823763.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E7E2063F76BDE4BB5B01A700A342612454DD466B50609DD971DD7B1B94581FA)
* **Context Data**：展示该应用冻屏事件的现场数据信息，包括堆栈信息（原始堆栈和还原堆栈，堆栈还原方法请参考[Crash堆栈还原](ide-operation-and-services.md#li37692225178)）、CPU信息、内存信息、热档位信息、页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/6Pwr2sL7QS2JnCKnqIEYWQ/zh-cn_image_0000002792863852.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD4B12578BB6DF42FA85D9E5C288510139066B218511D07BA2AF71DEA6AC2B9F)
* **Sampled Stack Logs**：展示该应用冻屏事件的采样栈日志信息，包括原始堆栈和还原堆栈。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/ik3ciowUQIOZaUS80vLXZg/zh-cn_image_0000002821823739.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=13EF14B58F9ADAC0E1BD6DDB28F29B55E10C65C6683FF76915F8AEA8B9D32E56)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/mMhEYOoIRdWVaWTYfeM2oQ/zh-cn_image_0000002792863864.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C10CD6D2B7DF33662DA1C32B314F9C5902349F7AED2A2BDE478C3D79C168130D)

### Resource Leak分析

从26.0.0版本开始新增Resource Leak，展示资源泄漏详情。Evidence Chain页签展示资源泄漏的证据链信息，包括主泄漏堆块和次泄漏堆块，每个泄漏堆块下又包含主泄漏方法和次泄漏方法。Context Data页签展示资源泄漏的现场数据。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示资源泄漏问题列表，支持按Top问题和ArkTS泄漏对象聚合筛选排序。
* 2号区域：从上到下，从左到右依次显示问题特征id、灰度任务id、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过灰度任务id搜索具体的某个资源泄漏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看资源泄漏发生的分布情况，下半部分显示该资源泄漏事件的可能原因。
* 7号区域：展示资源泄漏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/lqMXZuJdSYyI2jlZRF_k9A/zh-cn_image_0000002792863854.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=A995945CB53C7B55EF53FB33F94D864CEB026F99BB4F250D77A246CE1D9966A0)

不同的泄漏类型对应的详情页存在差异，此处以RSS\_LEAK为例。

* **Evidence Chain**：展示该资源泄漏事件的证据链信息，包括主泄漏堆块和次泄漏堆块，每个泄漏堆块下又包含主泄漏方法和次泄漏方法。每个泄漏方法下会显示堆栈分配详情、堆栈树分配、火焰树、原始/还原堆栈。

  堆栈分配详情：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/jLrgd_V_ST2XwCUYrwoT1A/zh-cn_image_0000002793023790.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=260F4CD2AE9148EA9067AFF7273E3FFE3BBC09946605B39B0D2B2CD2319D877F)

  堆栈树分配：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/Uv0jHYnASJSks13fPVHDKg/zh-cn_image_0000002793023802.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=96C37FB95559AB4A837B279544BC5FD503843DB2AB6C8789528398BDBBBD9D44)

  火焰树：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/Sg0g-8qiSCKri3svrgYCOg/zh-cn_image_0000002793023814.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2AC9C66C9F1AC7B0190BC2479B547C45382C24A2C91943C3E975F58428530BA)

  原始/还原堆栈（堆栈还原方法请参考[Crash堆栈还原](ide-operation-and-services.md#li37692225178)）：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/565hyB7-TmK6ytbUOV8vZQ/zh-cn_image_0000002792863832.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCAC82B040885EB3A7F3BEA7CC60E16F719F8C6D61C643DB8CE071F652E926B4)
* **Context Data**：展示该资源泄漏事件的现场数据信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/fHjfnF0QRdaZph6fcusV9Q/zh-cn_image_0000002792863862.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=57FE404575684A9B2F3DBE3CB31FAF12D9A7F66FDEDF16FEC0C32482653049D5)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/wcn8gEH-S9u5hp-6cheTtg/zh-cn_image_0000002821823749.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=051100C358F68370EC6F1DAE25A66FD2005A2EBA001D14D6427BCE69C851CE00)

## Metrics

### Crash分析

展示应用崩溃次数和崩溃率情况。

1号区域：通过tab页签可切换All，JsError（JavaScript崩溃错误），CppCrash（C++崩溃错误），OOM（内存导致的崩溃），ProcessKill（系统被强制终止），查看不同维度的崩溃次数、崩溃率进行分析。

2号区域：通过柱状图展示不同维度在所有的崩溃异常中的占比。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/8JpPl7TqTuSPLfNKCFIUKA/zh-cn_image_0000002821823737.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=5193CBB140B4824F25CFDAC5BFFDFC0634C114E6974BE4C0359C2C66918AC6EF)

**说明** 

ProcessKill将通过柱状图和饼图联动，点击柱状图，通过饼图展示具体某个时间段的ProcessKill的类型分布。

### Frame Loss分析

对连续丢帧情况进行多维度统计，便于快速定位问题所在位置。

1号区域：丢帧总览是统计最大维度的连续丢帧率。

* <6：连续低于6帧的丢帧率。
* 6-15：连续大于6帧，小于15帧的丢帧率。
* >15：连续大于15帧的连续丢帧率。

2号区域：按照Page，Scenes两个维度展示丢帧异常率TOP N的页面或者场景。点击饼图上的某个区域，将展示具体页面或者场景的连续丢帧率情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/8zu28FJTT_yj_9vByd5cjw/zh-cn_image_0000002793023808.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=5911C74246901FA361C18CB3D824858171CC1ED1E8A2499B1EA7A4DB3E995B28)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/-nvNag1cQqmCVM3xPE3wzQ/zh-cn_image_0000002793023810.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=495AAE7323ED2EDBE8B50E325D0862D175FE3C2F1A0BCF455FA5D655E6F484B7)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/npS4SGJUTlq0LKNAuHnljA/zh-cn_image_0000002821823767.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=090E9ED41F7DC54B811095069021909BF8F16282D90AB1C9310A93B6AF395DBE)

### Battery Usage分析

用于统计设备的总能耗以及前后台的能耗和耗电时长。

1号区域：能耗概览。通过折线图展示总能耗，前台能耗，后台能耗。

2号区域：展示前台能耗和耗电时长随Top 5设备器件分布情况。

3号区域：展示后台能耗和耗电时长随Top 5设备器件分布情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/l7j_5oVyRYygiOYoV5ZjnQ/zh-cn_image_0000002793023806.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=41489570B49A6B05143D22583CA2400128BD06120BCB4C5BCAFB4A87615CDF4E)
