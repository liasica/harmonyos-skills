---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-troubleshooting-0019
title: 点击跳转按钮无反应
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 故障排查 > 点击跳转按钮无反应
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:28+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:edbe6350f1fc5b150cff66a369cce3a5ebe1133afee7fa34d1dd7a46334f808d
---

## 问题现象

点击应用中的直达链接按钮，无任何反应，不进行跳转。

## 定位过程

1. 查看日志中报错部分，其中zolxb://navigateTo?json=中包含需要打开应用的应用名、跳转的应用内的url地址等。

   ```txt
   protocol info myprotocol://navigateTo?json={"page":"targetApp.open","data":{...}}, %{public}s
   page: [object Object], %{public}s
   protocolConfig.get undefined, %{public}s
   ```
2. 全局搜索zolxb://navigateTo?json=查看其实现逻辑，可以发现需要跳转的应用或页面均通过protocolConfig.get()方法来获取，而protocolConfig.get()方法在ProtocolMap页面中。
3. 日志中存在"page":"tbMall.open"，在initProtocolMap中set的应用名中查找该名字。
4. 检查main\_pages.json中是否正确配置了页面src，Router中url，或Navigation中target跳转路径是否与main\_pages.json中配置的一致。

## 分析结论

* 结论一：没有set此点击事件需要跳转的应用，导致get方法返回的值为undefined，无法进行跳转。
* 结论二：跳转页面没有在main\_pages.json中配置，Router中url和Navigation中target跳转路径填写错误。

## 修改建议

在方法中正确配置需要跳转的应用名称或通过openLink或startAbility接口来指定应用链接，拉起目标应用页面的方式来进行应用间的跳转。
