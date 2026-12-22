---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/map-kit-faq-0004
title: 地图服务功能兼容与报错常见问题
breadcrumb: FAQ > 应用服务开发 > 地图服务（Map Kit） > 常见问题 > 地图服务功能兼容与报错常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:56+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:a9d5dfc87e2b7b75c9af96f9b94bbae92ad3ae036b7fcb7e8ab9b75e6d009aea
---

**Q：debug版本及正式上架版本运行正常，但打包release版本在云真机测试时静态地图报错：1002600003应用身份校验失败。**

**A：**直接打包release版本安装到云真机无法通过验证，需要正式上架、邀请测试或公开测试才可以。

**Q：Map Kit是否支持设置地图语言？**

**A：**Map Kit当前不支持手动设置地图语言，Map Kit地图的语言是跟随系统语言设置的。

**Q：已开通地图服务并手动签名，为什么地图加载仍显示白屏？**

**A：**白屏是因为初始化地图失败，原因是自定义函数在MapController实例化前调用了MapController，导致访问了空实例。需要确保在MapController访问时，已完成MapController实例化。

**Q：放大缩小和我的位置组件是否支持自定义位置？**

**A：**当前放大缩小和我的位置组件不支持自定义位置。

**Q：Map Kit是否支持OpenHarmony？**

**A：**Map Kit当前不支持OpenHarmony。

**Q：调用Map Kit组件选择位置时报错1002600002，如何排查？**

**A：**该错误码通常与网络相关，可能是网络波动或地图服务联网权限被关闭导致。请进入设置>移动网络>流量管理>应用联网，点击右上角更多>显示系统程序，找到“地图服务”，检查联网权限是否开启。若联网权限已开启仍报错，请收集HiLog日志分析网络请求详情。
