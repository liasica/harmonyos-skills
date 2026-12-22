---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkts-kit-troubleshooting-0002
title: 华为登录页面白屏，点击无响应
breadcrumb: FAQ > 应用框架开发 > ArkTS语言 > 方舟编程语言（ArkTS） > 故障排查 > 华为登录页面白屏，点击无响应
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:18+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:e33debeec0b50f72fc0c6ec48f7a58b5566cfb58daf453de3179826faece60e7
---

## 问题现象

打开应用，应用图标加载后消失，跳转到华为一键登录页面白屏，点击滑动都无响应。

## 定位过程

1. 使用邮箱注册登录华为账号，不绑定手机号，打开应用，访问华为一键登录页面时出现白屏现象。而绑定手机号后再测试，功能正常。
2. 查看hilog日志，搜索关键字AuthorizationWithHuaweiID，发现应用获取华为账号用户的UnionID、OpenID、匿名手机号的请求被正常响应，返回的数据中存在UnionID和OpenID，但匿名手机号AnonymousPhone为空。

   ```txt
   06-20 14:09:46.781   57867-57867   C05320/应用包名/huaweiId_framewrok_base I WriteEndEvent:119# hiAppEvent WriteEndEvent: : {"api_name":"AuthorizationWithHuaweiID","app_id":"","begin_time":1750399786673,"end_time":1750399786781,"error_code":0,"result":0,"sdk_name":"AccountKit","trans_id":"transId_xxx"} 
   06-20 14:09:46.781   57867-57867   A03D00/应用包名/JSAPP I response.data {"authorizedScopes":["openid","quickLoginAnonymousPhone"],"extraInfo":{"localNumberConsistency":false},"openID":"xxx","unionID":"xxx"}
   06-20 14:09:46.781   57867-57867   A03D00/应用包名/JSAPP I unionID xxx
   06-20 14:09:46.781   57867-57867   A03D00/应用包名/JSAPP I openID xxx
   06-20 14:09:46.781   57867-57867   A00000/应用包名/testTag I Succeeded in authentication. AnonymousPhone is empty.
   ```
3. 排查应用华为一键登录页面的代码，当匿名手机号为空时，是否做了跳转到其他登录页面的处理。
4. 检查组件渲染逻辑是否和匿名手机号关联，从而导致了页面无内容加载，显示白屏。

## 分析结论

应用获取华为账号的匿名手机号时，未对为空的情况做处理，还将其作为判断条件，导致页面无内容加载，显示白屏。

## 修改建议

* 当获取到的匿名手机号为空，应用需要展示其他登录方式。
* 华为一键登录页面设计，可以参考Codelabs中的示例[Account Kit（华为账号一键登录）](https://developer.huawei.com/consumer/cn/codelabsPortal/carddetails/tutorials_NEXT-AccountKit-QuickLogin)。
