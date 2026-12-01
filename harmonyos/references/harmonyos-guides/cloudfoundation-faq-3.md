---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-3
title: 运行应用时提示“appid **** is not in white list, to skip”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 预加载 > 运行应用时提示“appid **** is not in white list, to skip”
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:32+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:3c54cd4419aa194ffe5f77cbb917f2ad526f810e7a7365b6a6ed740f5dfdd1e6
---

**问题现象**

运行应用时提示“appid \*\*\*\* is not in white list, to skip”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/V0tTAvYUQHieH6Ze_2b35w/zh-cn_image_0000002797992698.png?HW-CC-KV=V1&HW-CC-Date=20261201T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=76E7CD4E7205CED12D88597F17AB0C36C52631E79D8F31CEFE393AF38FF498EE)

**解决措施**

出现此错误，是因为手机白名单中未包含当前应用。可按照如下步骤排查和解决：

1. 确认云侧是否已开通云函数和预加载服务。须确保已成功开通。
2. 确认日志中提示的APP ID前缀与云侧创建应用的实际APP ID是否一致。若两者不一致，可能使用了错误的签名方式。请更改为[关联注册应用进行自动签名](ide-signing-auto.md#section6333421192714)或者[手动签名](ide-signing-manual.md)方式。
3. 手机端进入“设置->系统->日期和时间”，关闭“自动设置”开关，将“日期”往后加1天，然后卸载应用重新安装，应用会自动更新白名单。
