---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-operation-and-services
title: 运维分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 发布应用 > 运维分析
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:49+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:77d3d5269cd950619554003a5cdd7229aa96317a735dc52a76e4dded31bce979
---

DevEco Studio支持对已发布上架的应用在使用过程中出现的崩溃、应用冻屏、OOM、资源泄漏等问题进行定位分析，以及查看崩溃、卡顿、丢帧、能耗等异常问题的趋势和分布情况。

## 使用约束

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 页面布局

在DevEco Studio菜单栏点击**View > Tool Windows > Operation Analyzer**，进入运维服务页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/mM1Ph9m2RC6Nn-nMc1KKVg/zh-cn_image_0000002838591145.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3F708AF4AE157C6FA74BC196CA66FE36644868544469133255FB7A085CEE56C)

点击**Add account**按钮，登录华为账号并授权后，可以查看当前账号下应用异常情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/pA21gRvGT42Si33u2U9k2g/zh-cn_image_0000002810431250.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=14B7895EAB8DABDDDC44DD2CBD96FBF17FCB8C6FBF716FEC14F15030145B92CA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/2V6KY7wTTQ-a1jeLLMBd1g/zh-cn_image_0000002838711161.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EC7C6DDDF6CD086804974AD6939C363CBACA7F6AD03B0E2224C87C46DDF9193)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/F5deA_okQwGS2F6La38dyA/zh-cn_image_0000002838591133.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA1ADE2AAE6D5327D6418AC446EDD1AF146564DA9A0FEFFF1FD773FFBFBA169D)

* **Stack Info**：展示崩溃的堆栈日志信息，支持堆栈还原，并可跳转到具体的代码行查找问题。
  + **Raw Stack**：展示崩溃的原始堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/g4z3Ou9tT7i4YWiC7t1a6Q/zh-cn_image_0000002810431212.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B2407D6273B81C13FB1542B4B8C7F0F5408F09CB2835E7E149FA261AE186B83)
  + **Symbolicated Stack**：展示还原后的堆栈信息，堆栈还原需要先关联本地符号表或将符号表上传到云端进行解析，上传后符号表信息会在**Symbol Table**页签中显示。关联本地符号表或上传到云端成功解析还原后，如下图所示：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/he0Mrp_vSwii9SNElBGNog/zh-cn_image_0000002810591232.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=1310DC8B58C69AAA1C6E0DF74AE4323BD7FB10B0533ECF8DD2176C567D8E47B2)

    堆栈还原后，点击右上角的**Select related project**，关联堆栈对应的工程，即可通过堆栈中的超链接跳转到对应的源码。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/_eaLMD6yQMeOSiVU1wpszA/zh-cn_image_0000002810591238.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=9628E9858C7975875F9F1A6F9EF2D6E0C2150848E3A682BD0644677E39FA7500)
* **Context Data**：崩溃的现场数据，展示栈地址空间、寄存器信息、FD信息、页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/rGubPoGrS_KjT2lEIdyi1A/zh-cn_image_0000002838591127.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AE1740AECAAF7DC876F5780EE7F62F34A4876413CBDEF1006D676441B31505A)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/V_RoP4ykSYu3nP3pj0jhLw/zh-cn_image_0000002838591137.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF6C8771967FA7973877D510ECA5E0B6B3308B91A06B3D5ED8E7C08440AD124D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/R3t8cN-VTjCCbzYJWFjRVA/zh-cn_image_0000002810431216.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3461FAD46C121CCA430388A927605F646AF43C5E6F00696CA61AF5C63E0E26E)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/o6D_u8qaRimRVmYBLVsY5g/zh-cn_image_0000002838591139.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=7910B9A2FCD7ADE1D2E66979E10229D0121582CADAF3444B4931AE86AB6E02CA)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/_kkQsBFRQEyYAu40rAIrGw/zh-cn_image_0000002810591208.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=D623D7CC333C2B9344F0D11700C971D0C031A704145D015119E22BCFECA05779)

### OOM分析

从26.0.0版本开始新增OOM，展示内存溢出详情。Stack Info页签展示内存溢出的堆栈日志信息，支持堆栈还原，并可跳转到具体的代码行查找问题。Context Data页签展示内存溢出的现场数据。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示内存泄漏问题列表。
* 2号区域：从上到下，从左到右依次显示问题特征id、故障指纹、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过故障指纹搜索具体的某个内存泄漏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看内存溢出发生的分布情况，下半部分显示该内存溢出事件的可能原因。
* 7号区域：展示内存泄漏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/wWDO-GVfQqGN1EtWN3J_Og/zh-cn_image_0000002810431218.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F562E741746C10BB5478424E07580DE0AEFBD5C54434FA69E3C5F9D6F9993E2)

* **Stack Info**：展示内存泄漏事件的堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。支持堆栈还原，并可跳转到具体的代码行查找问题，具体操作方式请参考[Crash堆栈还原](ide-operation-and-services.md#li37692225178)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/HaNB-y7LTzGqqhysbSTyvg/zh-cn_image_0000002810431228.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=A14F94EC5C95486FDB35CBCCD298986C1FE4078E19F05D83069BD21A69AE40A8)

* **Context Data**：内存溢出的现场数据，展示页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/CkrOg67OSzqh3AjMV2Guug/zh-cn_image_0000002810431224.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1B56FD0EF461405E53F2EE6F66EA22DC90E2DB386BDA55B1F236F7B94B0567F)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/E-QHpd3lSC2OTJtEYgs6hQ/zh-cn_image_0000002838591129.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=6542336573DB796C734774A78975726256A38E5D71AB72339F8B9339237F9FAD)

### APP Freeze分析

从26.0.0版本开始新增APP Freeze，展示应用冻屏详情。Evidence Chain页签展示应用冻屏的证据链信息，包括3s和6s的主线程堆栈信息。Context Data页签展示应用冻屏的现场数据。Sampled Stack Logs页签展示采样栈的原始和还原堆栈。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示应用冻屏问题列表，支持按功能列表和耗时函数筛选排序。
* 2号区域：从上到下，从左到右依次显示问题特征id、故障指纹、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过故障指纹搜索具体的某个应用冻屏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看应用冻屏发生的分布情况，下半部分显示该应用冻屏事件的可能原因。
* 7号区域：展示应用冻屏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/tjLSxjvlTzqqgg_1yoc2vA/zh-cn_image_0000002838591123.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA4540E6BA1E1615AFF68989839BB92852E5DFBA40687AF7883C22590BF5111C)

不同的冻屏类型对应的详情页存在差异，此处以THREAD\_BLOCK\_6S为例。

* **Evidence Chain**：展示该应用冻屏事件的证据链信息，包括3s和6s的主线程堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/NDwCcCr1Ru2chSSScq7EUA/zh-cn_image_0000002838711163.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=85ED7C9DBF8FAF1BADA70C3C7DB6BE5223AE8EF1D3FA44437409D44E33408760)
* **Context Data**：展示该应用冻屏事件的现场数据信息，包括堆栈信息（原始堆栈和还原堆栈，堆栈还原方法请参考[Crash堆栈还原](ide-operation-and-services.md#li37692225178)）、CPU信息、内存信息、热档位信息、页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/o5VkIvwTTuyZM_52ai9zmg/zh-cn_image_0000002838591141.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=56E4E3B4E225B106FF6B6EAC6FD6B35BC6ACEDD03B60CB949E3B3D63979B05EE)
* **Sampled Stack Logs**：展示该应用冻屏事件的采样栈日志信息，包括原始堆栈和还原堆栈。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/5IZtVyz2R2ysRDJEXgl3jw/zh-cn_image_0000002810431246.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=300A6A7670FCF7A3B6BB66DED7F808D9EAA402E89348F3A721AC327AD345FEE7)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/toqfPLkgQviiADnJ0ij0QA/zh-cn_image_0000002838711145.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=9986C474D92B02150B02E8815B3CEAF75AC38289F389EEC1DCED4419F4CCF85A)

### Resource Leak分析

从26.0.0版本开始新增Resource Leak，展示资源泄漏详情。Evidence Chain页签展示资源泄漏的证据链信息，包括主泄漏堆块和次泄漏堆块，每个泄漏堆块下又包含主泄漏方法和次泄漏方法。Context Data页签展示资源泄漏的现场数据。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示资源泄漏问题列表，支持按Top问题和ArkTS泄漏对象聚合筛选排序。
* 2号区域：从上到下，从左到右依次显示问题特征id、灰度任务id、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过灰度任务id搜索具体的某个资源泄漏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看资源泄漏发生的分布情况，下半部分显示该资源泄漏事件的可能原因。
* 7号区域：展示资源泄漏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/5LyBjzjHTH20wkoarP17oQ/zh-cn_image_0000002810591240.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EE448012A14FC1E45BF466BBBCD72B6AD9242EBAA593A08DD930B0592679626)

不同的泄漏类型对应的详情页存在差异，此处以RSS\_LEAK为例。

* **Evidence Chain**：展示该资源泄漏事件的证据链信息，包括主泄漏堆块和次泄漏堆块，每个泄漏堆块下又包含主泄漏方法和次泄漏方法。每个泄漏方法下会显示堆栈分配详情、堆栈树分配、火焰树、原始/还原堆栈。

  堆栈分配详情：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/HAbbxlpLTPu4raQBeM56xg/zh-cn_image_0000002810591236.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB03B624CEFBC2DB8346B97C2F689A23DBF59B4C71811053F14CEDBDAE3DC848)

  堆栈树分配：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/mrpjpktmQq-Z9t-GCX8Egw/zh-cn_image_0000002838591165.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4311B2F457151980C64B7769DBD81B2D0810DB9A381AF121587C1CFA4226CE1)

  火焰树：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/VQ9w47qCQLqkFuYFlgqU0w/zh-cn_image_0000002810431226.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=19033B068F8917F9D9F9CFEDD2362EC8101B429BEF784AC789D4C87B481C4A4B)

  原始/还原堆栈（堆栈还原方法请参考[Crash堆栈还原](ide-operation-and-services.md#li37692225178)）：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/KKz1f1DcR3SMHI6QwEyM7g/zh-cn_image_0000002838711169.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=99C8F349DE53C8129BE2D716F013445A31FDFEE69E5859F534471C46AAD0BBAD)
* **Context Data**：展示该资源泄漏事件的现场数据信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/RG3cwgnRTQuS91k2EsldLQ/zh-cn_image_0000002838591121.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=63580A43C63752FE02136380201649C2075CE04A152DC1895B85046FF29E3357)
* **Symbol Table**：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/vtjigiUHSWSj7qtp5L-jBQ/zh-cn_image_0000002810591218.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=41AD638DFCCD41216C7A965FC015DD2F844E5352C23B962FDAC3B579930923F2)

## Metrics

### Crash分析

展示应用崩溃次数和崩溃率情况。

1号区域：通过tab页签可切换All，JsError（JavaScript崩溃错误），CppCrash（C++崩溃错误），OOM（内存导致的崩溃），ProcessKill（系统被强制终止），查看不同维度的崩溃次数、崩溃率进行分析。

2号区域：通过柱状图展示不同维度在所有的崩溃异常中的占比。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/VtbAA9UXStWjvR6vxDPggA/zh-cn_image_0000002838591159.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C5C435601F8038252678A07B50AEC5BAD883CDDE18CF39DD2A07C700D27C37E)

**说明** 

ProcessKill将通过柱状图和饼图联动，点击柱状图，通过饼图展示具体某个时间段的ProcessKill的类型分布。

### Frame Loss分析

对连续丢帧情况进行多维度统计，便于快速定位问题所在位置。

1号区域：丢帧总览是统计最大维度的连续丢帧率。

* <6：连续低于6帧的丢帧率。
* 6-15：连续大于6帧，小于15帧的丢帧率。
* >15：连续大于15帧的连续丢帧率。

2号区域：按照Page，Scenes两个维度展示丢帧异常率TOP N的页面或者场景。点击饼图上的某个区域，将展示具体页面或者场景的连续丢帧率情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/nE0yIKwhQJSJkhGtwcNQsA/zh-cn_image_0000002810431252.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C55474256744F97AB20266070BA34CD115D2BC5D220F535FBF906433390124E)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/J_VJIamhSM2oCzuhaqGkRQ/zh-cn_image_0000002810431232.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD10CC6B3B19C0B4707998CB1B2897A81D1A7D6B8CB16990BE31DFDE74007C48)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/T499dV9cQ0C67sdWOMCwkw/zh-cn_image_0000002838711167.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E957B704A5D965383ED8528E3FCF90452F800E915D52A73EFF54AB5686B46C8)

### Battery Usage分析

用于统计设备的总能耗以及前后台的能耗和耗电时长。

1号区域：能耗概览。通过折线图展示总能耗，前台能耗，后台能耗。

2号区域：展示前台能耗和耗电时长随Top 5设备器件分布情况。

3号区域：展示后台能耗和耗电时长随Top 5设备器件分布情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/wog496LbQhGr0b7JB344Uw/zh-cn_image_0000002838591163.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=E352AD71AA10D8EB0DE3A3C85C4BF034EF998C141239FB6998BF2459799145A4)
