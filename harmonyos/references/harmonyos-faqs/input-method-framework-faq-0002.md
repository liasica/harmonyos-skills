---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/input-method-framework-faq-0002
title: 如何关闭安全键盘
breadcrumb: FAQ > 应用框架开发 > 输入法框架 > 常见问题 > 如何关闭安全键盘
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:18+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:e59a15dc2279cb98f804648978a795d54f7dd4707b7a7f8dcf64bec976812607
---

**Q：自动化测试，如何关闭安全键盘（输入密码），当前输入密码弹出安全键盘，导致视频流黑屏？**

**A**：背景：安全键盘运行在可信执行环境中，提供数据隔离和防篡改功能。

导致黑屏原因：为保证数据安全，键盘弹出会强制占用图形资源关闭视频流（导致黑屏）。

若为了自动化测试，建议如下：

1、开发者通过预置输入值方式避开组件获取焦点弹出安全键盘。

2、也可以通过全局动态配置键盘来规避安全键盘（debug环境使用普通键盘，release环境使用安全键盘）。

3、黑屏期间，hypium仍可通过控件树查找到控件进行密码输入，密码输入完成登录成功后即可恢复正常状态，不影响自动化用例的执行。

4、若仍需避免黑屏界面，可开发一个临时关闭防截屏的版本（注释或移除调用[setWindowPrivacyMode](../harmonyos-references/arkts-apis-window-window.md#setwindowprivacymode9)(true)的代码）供自动化测试使用，并将被测设备的系统输入法替换为不带防截屏功能的输入法。
