---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-tsan
title: 使用TSan检测线程错误
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 使用TSan检测线程错误
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:38+08:00
doc_updated_at: 2026-12-22
content_hash: sha256:cca28169998bcc14a626a41d31932be03810e796d83e6f2f30bd71ca21b0035a
---

TSan（ThreadSanitizer）是一个检测数据竞争的工具。它包含一个编译器插桩模块和一个运行时库。TSan开启后，会使性能降低5到15倍，同时使内存占用率提高5到10倍。关于TSan的检测原理请参考[TSan](../best-practices/bpta-stability-tsan-detection.md)。

## 使用约束

* ASan、TSan、UBSan、HWASan不能同时开启，只能开启其中一个。
* TSan开启后会申请大量虚拟内存，其他申请大虚拟内存的功能（如gpu图形渲染）可能会受影响。
* TSan不支持静态链接libc或libc++库。

## 开启TSan

可通过以下两种方式开启TSan。

### 方式一

1. 点击**Run > Edit Configurations >** **Diagnostics**，勾选**Thread Sanitizer**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/7dxUZV5fSsmqc0ycwOZgkg/zh-cn_image_0000002793023756.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=87C807DA567126F1BC00A4B10710F73A535FBDC69CF5E2B242AADD83FD72CA18)
2. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为“-DOHOS\_ENABLE\_TSAN=ON”，表示以TSan模式编译so文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/HdMasSDWRy6MzpoVMgZmqQ/zh-cn_image_0000002821743707.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=06E07FCF661E9BCECF0AAEAC4C8F308A1E660B5618D99F91A5AD56AF8D0C84BE)

### 方式二

1. 修改工程目录下AppScope/app.json5，添加TSan配置开关。

   ```json5
    "tsanEnabled": true
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/hfLBqzakQtONJ70trcGUSA/zh-cn_image_0000002792863800.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=F66D89BE999A7434877D923FA5A3FD740B1ED8DE66336BBA7E73ABA77415A0CD)
2. 设置模块级构建TSan插桩。

   在需要开启TSan的模块中，通过添加构建参数开启TSan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

   ```json5
   "arguments": "-DOHOS_ENABLE_TSAN=ON"
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/eVYfmVdGRaiKLzmQga9Siw/zh-cn_image_0000002821743705.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1B674F4F53A551FACF1EB0C2E9B5462CB388890439CCDC3C56F981C313752E5)

## 使用TSan

1. 运行或调试当前应用。
2. 当程序出现线程错误时，弹出TSan log信息，点击信息中的链接即可跳转至引起线程错误的代码处。日志中的异常检测类型请参考[TSan异常检测类型](../doccenter-app-quality/bpta-stability-tsan-detection.md#tsan异常检测类型)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/0C0BIUmSQUO_wDcQ21BR7Q/zh-cn_image_0000002821743703.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=D24A8EC6B8DC2EECB49331FDC8EF4425621B211F1CA53C189CAB9BB0EF217399)
3. 如果是release应用，本地无工程代码，可以使用AnalyzeStackTrace功能，提供要解析堆栈的so，解析结果为源码地址。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/jl_W7PhFSf67IOiwSp7LOA/zh-cn_image_0000002792863798.png?HW-CC-KV=V1&HW-CC-Date=20261230T011638Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2CFF7D6F3B75005A49C2DE240040AD6BFAC0EE04AEFD1B4E22D9F366814C00B)
