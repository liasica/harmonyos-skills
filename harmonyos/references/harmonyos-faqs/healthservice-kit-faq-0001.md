---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/healthservice-kit-faq-0001
title: 运动健康服务接口调用与数据常见问题
breadcrumb: FAQ > 应用服务开发 > 运动健康数据服务（Health Service Kit） > 常见问题 > 运动健康服务接口调用与数据常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:09+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:3f2a851aab6cf61c81ea282810d4d3110a53b5ea54e6dc1c9795f42c8b39cfde
---

**Q：Health Service Kit接口是否支持在子线程调用？**

**A**：Health Service Kit接口，仅支持在主线程中调用，不支持在子线程中调用，否则getAuthorizations接口会报错："Failed to get authorization. Code: 1, message: System internal error. Now pid 62571 is not equal to tid 62682"。

**Q：提供了哪些运动健康数据？**

**A**：运动健康服务提供了一系列运动和健康数据类型，主要分三组：[采样数据](../harmonyos-guides/health-samplepoint.md)、[锻炼记录数据](../harmonyos-guides/health-exercisesequence.md)、[健康记录数据](../harmonyos-guides/health-healthsequence.md)。
