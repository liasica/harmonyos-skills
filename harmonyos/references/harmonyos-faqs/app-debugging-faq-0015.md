---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/app-debugging-faq-0015
title: 云真机调试黑屏及告警问题排查
breadcrumb: FAQ > DevEco Studio > 应用调试 > 常见问题 > 云真机调试黑屏及告警问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:19+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:e8c04bad6d9678d472d4bf447d73f0733cb632631022e6ecd163f660061a26d1
---

**Q：云真机设备勾选隐私政策后，进入登录页面时，云真机一直黑屏是什么原因？**

**A**：由于应用自身登录页设置了防截屏，此时云真机会显示黑屏，有两种方案可选：

1. 可以重新打包将防截屏开关关闭，参考文档[如何实现防截屏功能](arkui-uimana-faq-0010.md)。
2. 通过点击“获取控件树”按钮启动辅助控件绘制功能来完成账号登录。详情请参见[使用获取控件树按钮完成登录](../app/agc-help-clouddebug-debugapp-0000002289629821.md#section1851413117162)。

**Q：为什么调试期间调试设备出现了黑屏？**

**A**：详情请参见[为什么调试期间调试设备出现了黑屏](../app/agc-help-clouddebug-faq-0000002254916526.md#section104351522193512)。

**Q：云调试时一直提示检测到截屏、录屏或共享屏幕行为，以及检测设备开启了USB调试，点击确定后仍然反复告警，如何解决？**

**A**：云调试使用的是远程真机设备，需要开启USB调试并进行截屏、录屏、屏幕共享等操作才能正常调试，因此会触发应用的安全检测告警。关闭应用中截屏、录屏检测及USB调试检测等相关安全加固功能，重新打包后再进行云调试即可。
