---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-tsan
title: 使用TSan检测线程错误
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 使用TSan检测线程错误
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:35+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:d6e0301250bd5ced50220361acb54bc057c5cfb86c4432f7409d653608d6c8cf
---

TSan（ThreadSanitizer）是一个检测数据竞争的工具。它包含一个编译器插桩模块和一个运行时库。TSan开启后，会使性能降低5到15倍，同时使内存占用率提高5到10倍。关于TSan的检测原理请参考[TSan](../best-practices/bpta-stability-tsan-detection.md)。

## 使用约束

* ASan、TSan、UBSan、HWASan不能同时开启，四个只能开启其中一个。
* TSan开启后会申请大量虚拟内存，其他申请大虚拟内存的功能（如gpu图形渲染）可能会受影响。

## 开启TSan

可通过以下两种方式开启TSan。

### 方式一

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/rn-D6WkORg-a-DtRE3ouJg/zh-cn_image_0000002798591294.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=A02C95D711B7872A7E28EEB77FD4977A7EF26FA0D7C6B314BE399E74CDE3B6FD)按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/oqgZqUgIQ4--acdOd0VQRQ/zh-cn_image_0000002827191139.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7F8E67435A469C95372205B3639F0309F18717A534C0292ADDD6006E2D732E4 "单击放大")按钮打开配置界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/I11UK8c4Q9OqTQmWlpllBg/zh-cn_image_0000002798751212.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5F9311A24CD9A3D1E5CC495F170E09B6D665E79469DDA5D14520C62DD438BE2)
2. 在配置界面点击**故障分析**，勾选**数据竞争检测**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/xvyTqGmVSwqRxTbSgrF--w/zh-cn_image_0000002798591296.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=25686CCD0D1E68ED93E3ECBC30C561A2E988508728796A7C7BE04A03D156076F)
3. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为“-DOHOS\_ENABLE\_TSAN=ON”，表示以TSan模式编译so文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/dnXB_5bhSX6rxnqzX2GmaQ/zh-cn_image_0000002827031181.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=B948E8EF3F98A673296F2759E46086EF5215D72754E3BC97754A23A3E774D635)

### 方式二

1. 修改工程目录下AppScope/app.json5，添加TSan配置开关。

   ```screen
    "tsanEnabled": true
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/Yq_Sk0UfSuyQv_R-vSy75w/zh-cn_image_0000002798751210.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEAEAB9CAC42CBBD4C6672EE6B541E80C681F66BCA6EC04C7F399EC14FD2E475)
2. 设置模块级构建TSan插桩。

   在需要开启TSan的模块中，通过添加构建参数开启TSan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

   ```screen
   "arguments": "-DOHOS_ENABLE_TSAN=ON"
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/lVDNOBT_T7CcIyzGLffdFA/zh-cn_image_0000002827031183.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4E998D8FE04D8CC9FBC411807E149CDCD41CAF486C5EB4EA2E8DF4399BC3AD9)

## 使用TSan

1. 运行或调试当前应用。
2. 当程序出现线程错误时，弹出TSan log信息，点击信息中的链接即可跳转至引起线程错误的代码处。日志中的异常检测类型请参考[TSan异常检测类型](../best-practices/bpta-stability-tsan-detection.md#section1180812915516)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/gLwsZK5YQXif5cjG-zZS5A/zh-cn_image_0000002827031185.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=F61BC62FB860E2F3CAE067F1324FA0759749CA883A4F2E2A9316EF3BC8372D8C)
