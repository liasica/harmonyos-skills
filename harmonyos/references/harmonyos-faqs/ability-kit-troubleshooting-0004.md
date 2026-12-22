---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ability-kit-troubleshooting-0004
title: 应用内点击拉起第三方应用失败
breadcrumb: FAQ > 应用框架开发 > 程序框架 > 程序框架（Ability） > 故障排查 > 应用内点击拉起第三方应用失败
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:14+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:e134a759bb8050b5b602117ce6e2c5f66bbbf4bcf0cfd7805e107977a9612b20
---

## 问题现象

应用内点击第三方应用图标，出现短暂loading后，没有成功拉起跳转到第三方应用。

## 定位过程

**场景一：**

排查context.openLink(link, { appLinkingOnly: true })中使用的link链接是否正确。

**场景二：**

排查Want中的flags字段是否设置为FLAG\_START\_WITHOUT\_TIPS。

**分析结论**

**场景一：**

context.openLink(link, { appLinkingOnly: true })中使用的link链接不是https的链接。

**场景二：**

Want中的flags字段设置为FLAG\_START\_WITHOUT\_TIPS，导致没有能够匹配的应用，没有弹框提示。

## 修改建议

**场景一：**

context.openLink(link, { appLinkingOnly: true })中使用的link链接，必须为https开头的链接，参考如下：

```ts
let link: string = "https://www.example.com/programs?action=showall";
```

**场景二：**

flags字段非必填字段可省略，参考如下：

```ts
let want: Want = {
  uri: "link://www.example.com"
};
```
