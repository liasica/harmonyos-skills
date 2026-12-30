---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer-faqs
title: 应用与元服务体检常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 应用与元服务体检常见问题
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:38+08:00
doc_updated_at: 2026-12-29
content_hash: sha256:ffb49b434e4a29f821da61a70fde962ac227e30734d024071e239738ca32677e
---

## DevEco Studio 26.0.1及以上版本中UX检测报告不展示自动修复入口

**问题现象**

在DevEco Studio 26.0.1及以上版本中执行UX检测后，检测报告内的点击热区和离手减速动效一致性诊断项不再展示自动修复功能入口。

**可能原因**

因CodeGenie能力下线，新版本已屏蔽AppAnalyzer快捷调用CodeGenie的分析入口，该入口无法恢复；重新安装、清理缓存或重启DevEco Studio均无效。

**解决措施**

如需继续使用自动修复能力，可将检测报告中的相关诊断信息复制至DevEco Code对话窗口，由DevEco Code根据诊断信息协助修复问题。
