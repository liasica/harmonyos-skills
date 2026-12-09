---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/deveco-studio-hmos-new-features-2601
title: 新增和增强特性
breadcrumb: 版本说明 > 最新版本(26.0.1) > 26.0.1 > DevEco Studio（鸿蒙电脑版） > 新增和增强特性
category: harmonyos-releases
scraped_at: 2026-12-09T12:36:10+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:747b0c7727b96f35286f8edb00676c316f7569efa75c370726d4a46b4d1a1437
---

鸿蒙电脑DevEco Studio提供开发、构建、调试、调优等能力，集成DevEco Code工具，为开发者打造一站式开发体验。和Windows/macOS版DevEco Studio相比，鸿蒙电脑DevEco Studio在部分能力上仍有差异，具体差异请参见[工具能力差异](../harmonyos-guides/ide-hmos-tools-overview.md#section1450195620327)。

## DevEco Studio 26.0.1 Beta1（26.0.1.222）

### 兼容性配套关系

DevEco Studio 26.0.1.222携带的工具列表、支持的API范围及开发态版本号信息如下：

**表1** DevEco Studio

| 组件 | 版本 | 说明 |
| --- | --- | --- |
| HarmonyOS SDK | HarmonyOS SDK 26.0.1 Release | - |
| Hvigor | 7.26.15 | 编译构建工具DevEco Hvigor（以下简称Hvigor）。 |
| ohpm | 6.0.1 | OpenHarmony三方库的包管理工具。 |
| modelVersion | 26.0.1 | 开发态版本号。 |
| [compatibleSdkVersion](../harmonyos-guides/ide-hmos-hvigor-build-profile-app.md#section45865492619) | 最低兼容版本：5.0.0(12) | 标识应用/元服务运行所需兼容的最低SDK版本。 |
| [compileSdkVersion](../harmonyos-guides/ide-hmos-hvigor-build-profile-app.md#section45865492619) | 26.0.1 | 标识编译应用/元服务所使用的SDK版本。 |
| [targetSdkVersion](../harmonyos-guides/ide-hmos-hvigor-build-profile-app.md#section45865492619) | 5.0.0(12)~26.0.1 | 标识应用/元服务运行所需目标SDK版本，介于compatibleSdkVersion和compileSdkVersion之间。 |

### 新增和增强特性

* 支持开发API 26.0.1工程。
* 工程级build-profile.json5文件的packOptions下新增installerMode字段，用于指定构建APP时，是否产出本地安装应用包，本地安装应用包不支持上架应用市场。具体请参考[工程级build-profile.json5文件](../doccenter-deveco-studio/ide-hmos-hvigor-build-profile-app.md)。
