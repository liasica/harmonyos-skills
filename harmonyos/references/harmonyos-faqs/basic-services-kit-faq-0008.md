---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/basic-services-kit-faq-0008
title: Pocket2和PuraX机型进行UI适配，怎么区分
breadcrumb: FAQ > 系统开发 > 基础功能 > 基础服务（Basics Service） > 常见问题 > Pocket2和PuraX机型进行UI适配，怎么区分
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:40+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:4f181a0195d8146d6477a2ce5bf6d8216c9bc6f3809c006cc5468cc5c23a12bf
---

**Q：Pocket2和PuraX机型进行UI适配，请问怎么区分这两个机型？**

**A**：Pocket2和PuraX机型在展开态时都是横向断点sm，纵向断点lg，无法通过断点区分。可根据当前机型来判断，通过[设备信息](../harmonyos-references/js-apis-device-info.md)的marketName字段获取外部产品系列名称。
