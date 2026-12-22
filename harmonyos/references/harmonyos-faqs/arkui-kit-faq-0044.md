---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-faq-0044
title: 弹窗在平板横竖屏切换后不显示
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 常见问题 > 弹窗在平板横竖屏切换后不显示
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:27+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:fd996cf5b53228d96d1123480c9712cbc7b4508aae7cef8d172cee6c854e81f8
---

**Q：应用弹窗无论在横屏下点击打开，旋转至竖屏显示，还是在竖屏下打开，旋转至横屏显示，弹窗都会消失不显示？**

**A**：目前子窗Popup在宿主窗口方式变化（平移、旋转）时，Popup会主动关闭。若期望在横竖屏旋转下依旧保留弹窗显示的场景，建议使用自定义弹窗实现，可参考[自定义弹窗](../harmonyos-references/ts-methods-custom-dialog-box.md)官方文档。
