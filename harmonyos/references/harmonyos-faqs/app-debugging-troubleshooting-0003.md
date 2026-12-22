---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/app-debugging-troubleshooting-0003
title: OpenHarmony应用调试与运行报错故障排查
breadcrumb: FAQ > DevEco Studio > 应用调试 > 故障排查 > OpenHarmony应用调试与运行报错故障排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:19+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:f09273c9babb73b29b65eb77e2dbeb12ab1f244cdd3f57aff6fb220b591496a5
---

## debug调试证书报错

### 问题现象

OpenHarmony项目debug调试报错：报错信息如下：

```txt
Error Code:10106002  Error Message:error: not supported in non-app-provision mode.
Error cause: The application specified by the aa tool is a Release version and does not support Debug mode
  Try the following:
  > The same application can be compiled with the Debug mode process to produce an application that supports Debug mode
  > MoreInfo: xxx/openharmony/docs/blob/master/zh-cn/application-dev/tools/aa-tool.md
Error while Launching ability
```

### 定位过程

根据报错信息是由于证书问题导致运行失败。

### 分析结论

当前OpenHarmony项目通过DevEco Studio自动签名生成的.p7b文件类型是release，不支持Debug模式运行。

### 修改建议

先在HarmonyOS模式下生成调试证书，再切换回OpenHarmony模式进行开发和调试。

## C++模板工程运行报错

### 问题现象

使用DevEco Studio 5.0创建C++模板工程，运行到OpenHarmony 5.0的设备上报错。

```txt
Error message:Cannot read property add of undefined
```

### 定位过程

由于系统不支持导致报错。

### 分析结论

DevEco Studio 4.1Beta1版本及之后默认创建HarmonyOS工程，而不是OpenHarmony工程。

### 修改建议

修改工程级build-profile.json5文件中将runtimeOS从"HarmonyOS"修改为"OpenHarmony"。
