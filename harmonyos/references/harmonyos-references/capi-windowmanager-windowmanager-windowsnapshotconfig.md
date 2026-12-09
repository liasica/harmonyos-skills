---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-windowmanager-windowmanager-windowsnapshotconfig
title: WindowManager_WindowSnapshotConfig
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > C API > 结构体 > WindowManager_WindowSnapshotConfig
category: harmonyos-references
scraped_at: 2026-12-09T12:41:14+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:4f590ca3dc0014508fab38a272257ca4dc498d0ade4fd49d7eaa93ce6fab6f61
---

```c
typedef struct {...} WindowManager_WindowSnapshotConfig
```

## 概述

主窗口截图的配置项。

**起始版本：** 21

**相关模块：** [WindowManager](capi-windowmanager.md)

**所在头文件：** [oh\_window\_comm.h](capi-oh-window-comm-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| bool useCache | 是否使用主窗口的已有截图。默认值为true。 true表示使用主窗口的已有截图，若主窗口无保存的截图，则使用主窗口的最新截图。false表示使用主窗口的最新截图。 |
