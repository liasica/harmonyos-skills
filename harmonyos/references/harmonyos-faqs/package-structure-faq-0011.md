---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/package-structure-faq-0011
title: 如何解决HAR包资源被覆盖问题
breadcrumb: FAQ > 应用框架开发 > 程序包结构 > 常见问题 > 如何解决HAR包资源被覆盖问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:12+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:e4c80df120144d594e3a04eae43d9bb23a227651b70e08671fd0dabf18f017c0
---

**Q：了解到HAR中的资源优先级最低，如何规避HAR包资源被覆盖问题？**

**A**：规避HAR包资源被覆盖问题的方式如下：

* 在HAR包中为所有资源（如图片、字符串、颜色等）添加唯一前缀（如模块名缩写），之后就可以指定引用HAR包中的资源。
* 为不同HAR模块创建专属的资源子目录，将HAR包中的资源按功能或模块分类存放。
* 使用别名引用资源，避免硬编码资源ID。
