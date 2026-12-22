---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ability-kit-faq-0020
title: 应用图标名称包名来源覆盖与显示常见问题
breadcrumb: FAQ > 应用框架开发 > 程序框架 > 程序框架（Ability） > 常见问题 > 应用图标名称包名来源覆盖与显示常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:14+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:2bf99614445b258bf80105a65c4b57f3d4e85fc9b6be87af94e069b2d22f59d8
---

**Q：HarmonyOS 开发者中心配置的图标和包名，会覆盖HAP包中配置的图标和包名吗？**

**A：**HarmonyOS 开发者中心的包名是强制校验项，HAP包必须主动匹配，而非被覆盖。HarmonyOS 开发者中心的图标配置仅影响应用市场展示和设置界面，桌面图标由HAP包的module.json5直接控制。参考以下覆盖规则：

* 包名覆盖规则：不会自动覆盖：HarmonyOS 开发者中心配置的包名不会直接覆盖HAP包中的bundleName。相反，HAP包的bundleName必须与HarmonyOS 开发者中心创建应用时填写的包名严格一致，否则上传软件包时会因包名冲突而失败。手动维护一致性：开发者需确保module.json5或app.json5中的bundleName字段与HarmonyOS 开发者中心应用配置的包名一致。
* 图标覆盖规则：桌面图标由HAP包决定：应用在设备桌面显示的图标由HAP包中module.json5的icon字段配置的图标资源决定。设置中的图标可能被覆盖：如果通过build-profile.json5的products配置了不同产物的icon字段，这些配置会覆盖app.json5中的默认设置，但仅影响设置界面中的应用信息显示，不影响桌面图标。

**Q：接入了隐私托管，应用图标和应用名称的来源是什么？**

**A：**隐私托管中的应用图标和应用名称是从应用安装包中直接读取的，需确保配置文件中的icon和label引用的资源与上架应用市场时填写的一致。

**Q：app.json5和module.json5中配置的label分别显示在哪里？两者有优先级关系吗？是否必须保持一致？**

**A：**app.json5中的label标识整个应用的名称，用于在应用界面内展示当前应用，具体显示场景包括设置应用中展示应用列表、隐私管理中展示应用申请的权限、通知栏中展示发出通知消息的应用。module.json5中的label标识UIAbility组件对用户显示的名称，用于在设备桌面上展示当前应用，具体显示场景包括桌面显示图标和最近任务列表中显示。两者存在明确的优先级关系，module.json5中的label优先级更高。两者不需要保持一致，可以配置不同的值。app.json5中的label是必选参数，不可缺省；module.json5中的label在DevEco Studio 5.0.3.800版本及之后不再强制要求配置，可缺省。详情可参考[配置优先级和生成策略](../harmonyos-guides/layered-image.md#配置优先级和生成策略)。
