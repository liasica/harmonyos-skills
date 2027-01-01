---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/security-basic-quality-test-faq-0001
title: DevEco Testing安全基础质量测试常见问题
breadcrumb: FAQ > DevEco Testing > 常见问题 > DevEco Testing安全基础质量测试常见问题
category: harmonyos-faqs
scraped_at: 2027-01-01T09:25:07+08:00
doc_updated_at: 2026-12-31
content_hash: sha256:039e91bef061a5200d1f898690d0388897d610116b9ca2f33fe042f5a6529770
---

**Q：安全基础质量测试如何测试？有什么注意点？测试报告如何查看分析？**

**A**：操作步骤如下：

1. 进入DevEco Testing客户端，左侧菜单栏点击专项测试-[安全基础质量测试](../harmonyos-guides/other-test.md#section2492910181110)，选择设备（连接单台设备默认展示设备SN号，连接多台设备时可根据SN号选择执行设备），上传应用包，点击创建任务。

   注意点：

   * 支持多台设备同时执行，测试设备中根据SN号选择对应的设备，然后创建任务。
   * 安装包支持hap、app、zip类型，多个hap包的应用可以直接使用app包或者打包成zip来执行安全测试。
   * 系统版本支持HarmonyOS 5.0及以上版本。
2. 执行完成，如果有检测不通过项，详细日志列点击查看，问题列表-问题描述中可以查看到具体报错信息。
3. 问题列表中修复指南列点击查看，可以跳转到对应文档，参考文档进行修改。

**Q：DevEco Testing的安全基础质量测试为什么需要选择应用包，不能选择已安装应用？**

**A**：安全基础质量测试会对应用的组件安全、配置安全、通知、选择和同意、向第三方披露等规则进行测试，所以需要选择应用包。

**Q：测试报告中“应用权限申请遵循最小化原则”测试结果不通过如何定位？**

**A**：定位步骤如下：

1. 查看问题描述中所列的异常权限：
2. 在[module.json5配置文件](../harmonyos-guides/module-configuration-file.md)中requestPermissions字段下面找到问题描述所列的权限，在[应用权限列表](../harmonyos-guides/app-permissions.md)中查找权限名称：确认是否支持、权限是否废弃、权限拼写是否有误。

**Q：测试报告中“应用所需权限必须在应用的配置文件中严格按照权限开发指导逐个声明”测试结果不通过如何定位？**

**A**：定位步骤如下：

1. 查看问题描述中报错原因。
2. 在module.json5配置文件中查找该权限，因为ohos.permission.ACCESS\_BLUETOOTH是UserGrant权限，所以usedScene是必填项，需要补充usedScene属性。参考文档[在配置文件中声明权限](../harmonyos-guides/declare-permissions.md#在配置文件中声明权限)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/uthm7NAcSXmpS-p3zTq2VQ/zh-cn_image_0000002846368167.png?HW-CC-KV=V1&HW-CC-Date=20270101T012507Z&HW-CC-Expire=31536000000&HW-CC-Sign=B884F434AA66EF0B958EFE80C7E514F3B9C7AE0630873EFA78283BFA4378C24B)

   权限类型确认可查看[应用权限列表](../harmonyos-guides/app-permissions.md)。
