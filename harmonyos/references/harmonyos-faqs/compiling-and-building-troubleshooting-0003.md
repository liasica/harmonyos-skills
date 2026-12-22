---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/compiling-and-building-troubleshooting-0003
title: 打包App报错：input module vendor is different
breadcrumb: FAQ > DevEco Studio > 编译构建 > 故障排查 > 打包App报错：input module vendor is different
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:13+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:060aa105055ac99ac8c6cf6ce155d1cd89e77fa3c2b51a87315be1172500a3c7
---

## 问题现象

打包App报错：

```shell
hvigor ERROR: Failed ::PackageApp... 
> hvigor ERROR: Tools execution failed.
2024/03/03 11:31:45.825 - Ohos BundleTool [Error]: input module vendor is different.
2024/03/03 11:31:45.827 - Ohos BundleTool [Error]: some app variable is different.
2024/03/03 11:31:45.827 - Ohos BundleTool [Error]: Compressor::compressAppMode compress failed.
2024/03/03 11:31:45.840 - Ohos BundleTool [Error]: Compressor::compressProcess Bundle exception.
2024/03/03 11:31:45.840 - Ohos BundleTool [Error]: Compressor::compressProcess compress failed.
2024/03/03 11:31:45.841 - Ohos BundleTool [Error]: CompressEntrance::main exit, compress failed
```

## 定位过程

报错提示：input module vendor is different，打包模块的vendor不一致。检查各模块的vendor字段是否存在且一致。

## 分析结论

**场景一：** 打包模块的vendor不一致。

**场景二：** app.json5文件缺失了vendor字段。

## 修改建议

* **场景一：**

  打包时检查应用了哪些模块，使各模块的vendor配置保持一致。排查方法如下：

  1. File-> Settings -> Build, Execution, Deployment -> Build Tools -> Hvigor中将Use log level改成Debug。
  2. 重新执行Build apps。
  3. Build日志中搜索“app\_packing\_tool”，查看入参：--hap-path、--hsp-path的对应信息，可得构建app时所有依赖的hsp和hap。
  4. hsp和hap的vendor要一致。
* **场景二：** 在app.json5中补全vendor字段信息。

  ```json
  {
    "app": {
      "vendor": "example",
      // ...
    }
  }
  ```
