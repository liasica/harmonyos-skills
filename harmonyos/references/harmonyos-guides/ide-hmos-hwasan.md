---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hwasan
title: 使用HWASan检测内存错误
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 使用HWASan检测内存错误
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:47+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:a472499f2204e894446e12a62540e62db11db28d6aff73d2ac1ca854146eb2a3
---

HWASan（Hardware-Assisted Address Sanitizer）是一款类似于[ASan](ide-hmos-asan.md)的内存错误检测工具。与ASan相比，HWASan使用的内存减少很多，因而更适合用于整个系统的清理。关于HWASan的检测原理请参考[HWASan检测原理](../best-practices/bpta-stability-address-sanitizer-principle.md#section187526511146)。

在适配过程中，若遇到应用崩溃等问题，可参考[适配常见问题](../best-practices/bpta-stability-address-sanitizer-faq.md)。

## 约束与限制

* HWASan检测仅适用于AArch64架构的硬件。
* ASan、TSan、UBSan、HWASan不能同时开启，四个只能开启其中一个。

## 开启HWASan

### 方式一

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/gPoi0-uSTF6CiahpXNHGCQ/zh-cn_image_0000002810327258.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBC27377A3BB49BD65E61014A7FB089467781F07CB643EEAD508CF601446090B)按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/jlourBpLS5CLXs0-RNe48g/zh-cn_image_0000002838367193.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B24F8EF71523B76A665534E16CA618A7AE548A56439328420FD3CF2D706CBB3 "单击放大")按钮打开配置界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/T05Mv_EnRSOQdxDvGqKNMA/zh-cn_image_0000002810167274.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=592CECF6EC8DDBBE629753C4281943528E83C142F1E7066F1A5F993EA9863BEA)
2. 在配置界面点击**故障分析**，勾选**硬件辅助地址检测**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/O0-ZJjOQQ1OvhDTIUoLXlg/zh-cn_image_0000002810327260.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B2FE262CF57E07AEDACC2FEF82B9CA1D6D561CBB446420FCAE0CBC71D9D25A7)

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
2. 当程序出现内存错误时，弹出HWASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处。日志中各字段的说明请参考[HWASan日志规格](address-sanitizer-guidelines.md#hwasan日志规格)，异常检测类型请参考[HWASan异常检测类型](../best-practices/bpta-stability-hwasan-detection.md#section207321025115510)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/VXozbH48Qg-5PXcPzguA4A/zh-cn_image_0000002810167276.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=D815FFA7B5EEE503945C21F655640275EA9875FDA97B4A3E4C5505EC461C65CD)
