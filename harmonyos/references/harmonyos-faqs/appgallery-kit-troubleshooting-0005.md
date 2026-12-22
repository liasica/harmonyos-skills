---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/appgallery-kit-troubleshooting-0005
title: 上架发布应用失败，提示“请使用发布版本的API开发应用申请上架”
breadcrumb: FAQ > 应用服务开发 > 应用市场服务（AppGallery Kit） > 故障排查 > 上架发布应用失败，提示“请使用发布版本的API开发应用申请上架”
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:b6643cbde737931008302ef8015d78273f206b0f380fd90b7645cce5774c7286
---

## 问题现象

提交应用并上架发布应用被拒，报错信息提示如下：

“请使用发布版本的API开发应用申请上架”。

## 定位过程

应用上架被拒提示使用发布版本的API时，从以下三个方面进行排查：

1. 检查开发工具版本是否为Beta版本。DevEco Studio可通过上方操作栏Help > About DevEco Studio查看工具版本；Command Line Tools可查看文件路径下的version.txt确定版本。Beta版本的工具生成的应用包会被标记为使用Beta API。
2. 检查项目的build-profile.json5文件中targetSdkVersion和compatibleSdkVersion配置是否为Beta版本。
3. 检查工程代码中是否使用了Beta版本的API。

优先检查app包内pack.info文件中的releaseType字段，若releaseType为Beta，则重点排查开发工具版本。

## 分析结论

应用上架未使用发布版本的API。

## 修改建议

检查app包内pack.info文件中的releaseType是否为Release，若不是则按以下步骤修复：

1. 若DevEco Studio或Command Line Tools为Beta版本，请替换为Release版本的工具，然后在开发工具中重新配置和编译。Release版本的工具可在[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-studio)获取，具体版本信息可参考[版本说明](../harmonyos-releases/overview-allversion.md)。
2. 若build-profile.json5中targetSdkVersion或compatibleSdkVersion为Beta版本，请将其修改为Release版本。
3. 若工程代码中使用了Beta版本的API，请将其替换为Release版本的API实现或去除。

HarmonyOS应用不限定API版本，应用发布版本的API兼容性可参考：[应用开发中的兼容性场景开发指导](../harmonyos-releases/app-compatibility-scenarios.md)。

是否Release看的是IDE内置SDK的releaseType，并非API版本是否Release。例如：6.0Beta5版IDE内置SDK的releaseType是Beta版本，即使应用设置compatibleSdkVersion为“5.0.0(12)”，releaseType仍然为Beta。
