---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hwasan
title: 使用HWASan检测内存错误
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 使用HWASan检测内存错误
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:52+08:00
doc_updated_at: 2026-12-22
content_hash: sha256:30930894900dd6816f397f37f51893da70c7592608bfaf73ca37dd97757e4654
---

HWASan（Hardware-Assisted Address Sanitizer）是一款类似于[ASan](ide-hmos-asan.md)的内存错误检测工具。与ASan相比，HWASan使用的内存减少很多，因而更适合用于整个系统的清理。关于HWASan的检测原理请参考[HWASan检测原理](../doccenter-app-quality/bpta-stability-address-sanitizer-principle.md#hwasan检测原理)。

在适配过程中，若遇到应用崩溃等问题，可参考[适配常见问题](../best-practices/bpta-stability-address-sanitizer-faq.md)。

## 约束与限制

* HWASan检测仅适用于AArch64架构的硬件。
* ASan、TSan、UBSan、HWASan不能同时开启，四个只能开启其中一个。

## 开启HWASan

### 方式一

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/byzuaYV7SXyiIzhw0SejQw/zh-cn_image_0000002810327258.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE9F40A667BDF66E2525744859F943CA1F383B8E72D8B173888AFEB716E8905E)按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/IxWUXBAaQ2yUyVp1JxWPPg/zh-cn_image_0000002838367193.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=30CEB09FCD56B47BCB9E517C29E72DD38108C18BE14FDAED7A5720EDA2FC7247 "单击放大")按钮打开配置界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/8vRkJ0HaROqr9jWKu2-1tQ/zh-cn_image_0000002810167274.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=B040B19D4BD83FBEFD30391B68CDBA29F4833564D8B16C4944B660A87D0272DD)
2. 在配置界面点击**故障分析**，勾选**硬件辅助地址检测**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/AqQP17rUS2yNoGxFqRm3og/zh-cn_image_0000002810327260.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=23142494C7F9E470DBF6C95B9E10655A4118193529901B1B2EF5D850534E85C1)

### 方式二

1. 修改工程目录下的AppScope/app.json5文件，添加HWASan配置开关。

   ```json5
   "hwasanEnabled": true
   ```
2. 在需要开启HWASan的模块级build-profile.json5中，添加构建参数开启HWASan检测插桩。

   ```json5
   "buildOption": {
     "externalNativeOptions": {
       "arguments": ["-DOHOS_ENABLE_HWASAN=ON"]
     }
   }
   ```

## 使用HWASan

1. 运行或调试当前应用。
2. 当程序出现内存错误时，弹出HWASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。日志中各字段的说明请参考[HWASan日志规格](address-sanitizer-guidelines.md#hwasan日志规格)，异常检测类型请参考[HWASan异常检测类型](../doccenter-app-quality/bpta-stability-hwasan-detection.md#hwasan异常检测类型)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/bwe2gWh4RdCy0j4ySuTBZA/zh-cn_image_0000002810167276.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F10301B0AE526A60E2A4EA18663E752A6D01B9AA02CDF3153BBD5E2C8B2F478)
