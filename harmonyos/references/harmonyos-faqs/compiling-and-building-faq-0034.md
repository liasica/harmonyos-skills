---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/compiling-and-building-faq-0034
title: "如何解决编译报错“ Error: 'icon' value `$media:icons` invalid value.”的问题"
breadcrumb: "FAQ > DevEco Studio > 编译构建 > 常见问题 > 如何解决编译报错“ Error: 'icon' value `$media:icons` invalid value.”的问题"
category: harmonyos-faqs
scraped_at: 2026-12-14T17:05:14+08:00
doc_updated_at: 2026-12-14
content_hash: sha256:11683374ffc0b69e1214ad22f989e153d50c8b48382c342e199e0c0de07a4102
---

**Q：如何解决编译报错“ Error: 'icon' value $media:icons invalid value.”的问题？**

**A**：编译报错。

```text
ERROR: Failed :entry:default@CompileResource...
ERROR: Tools execution failed.
Error: ref `$media:icons` don't be defined.
Error: 'icon' value `$media:icons` invalid value.
at D:\project\process_profile\default\module.json
Detail: Please check the message from tools.
```

报错原因：引用的资源不存在时，编译错误指向build目录中的文件路径。

常见场景：

1. 资源文件未添加。
2. 资源文件被意外删除。

解决方案：根据报错的资源ID全局搜索，使用右上角的查找按钮，确认报错的资源是否存在。
