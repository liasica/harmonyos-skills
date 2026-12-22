---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkweb-kit-faq-0009
title: PC浏览器中网页无法正常显示如何处理
breadcrumb: FAQ > 应用框架开发 > Web框架 > Web开发（ArkWeb） > 常见问题 > PC浏览器中网页无法正常显示如何处理
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:24+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:4f8c987cb05dcce6c0668c177fbf7e15da73fc5b3da872cb75ba8ef891f613ed
---

**Q：在HarmonyOS操作系统的PC上使用浏览器访问部分网页时，可能出现网页无法打开、网页内容加载不出来或网页title显示乱码的情况，应该如何处理？**

**A：**出现该问题的原因是该网页对应的代码没有适配HarmonyOS的UA，解决方案有两种：

* 方案一：打开网页-->点开右上角四个点-->点击菜单栏的浏览器UA标识-->点击电脑版。
* 方案二：修改网站的代码，适配HarmonyOS的UA，具体可[参考文档](../harmonyos-guides/web-default-useragent.md)。

若修改UA后问题仍然存在，需确认网站服务端是否对Sec-CH-UA进行了限制。Sec-CH-UA请求头会携带设备平台信息，即使修改了UA，开启Sec-CH-UA后服务端仍可识别设备平台并进行内容分流，需要推动网站服务商放开对Sec-CH-UA的限制。
