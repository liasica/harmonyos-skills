---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-uimana-troubleshooting-0018
title: 上层组件滑动时，下层组件同步滑动
breadcrumb: FAQ > 应用框架开发 > UI框架 > UI界面 > 故障排查 > 上层组件滑动时，下层组件同步滑动
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:57+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:368843c22da6a036b6c3852b10b0ce3bb62ece3d041b8fcda44368ebdecd7984
---

## 问题现象

当上层组件被滑动时，下层组件也同步滑动。例如，登录页面覆盖在地图之上，但用户在登录页面进行滑动时，地图也随之滑动，导致交互逻辑不符合预期。

## 定位过程

全局搜索关键词hitTestBehavior，可以看到对登录页面（上层组件）的触摸测试类型设置为了HitTestMode.Transparent，其特性是不阻塞兄弟节点的触摸测试，导致地图组件（下层组件）仍然能够接收并响应触摸事件，从而出现同步滑动的现象。

## 分析结论

上层组件的hitTestBehavior设置为HitTestMode.Transparent，导致下层组件仍能接收触摸事件，造成滑动行为的同步。

## 修改建议

将上层组件触摸测试类型设置为HitTestMode.Default或者HitTestMode.Block。
