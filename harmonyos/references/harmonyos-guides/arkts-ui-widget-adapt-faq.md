---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-widget-adapt-faq
title: ArkTS卡片适配常见问题
breadcrumb: 指南 > 应用框架 > Form Kit（卡片开发服务） > ArkTS卡片开发（推荐） > ArkTS卡片适配常见问题
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:16+08:00
doc_updated_at: 2026-09-04
content_hash: sha256:c8ab430641891c93860c37a65ec5d03844fd2a215e39e05e0f8f2d8a13afc11d
---

## ArkTS卡片使用V2装饰器进行状态管理

ArkTS卡片开发支持V2装饰器语法(如[@ObservedV2](arkts-new-observedv2-and-trace.md)、[@ComponentV2](arkts-create-custom-components.md#componentv2))，建议开发者使用V2装饰器替代V1语法进行状态管理，以获得更优的组件渲染性能和状态同步能力。

完整的语法差异对比、迁移步骤及示例代码，请参见官方文档： [V1->V2迁移指导概述](arkts-v1-v2-migration.md)。

## 如何定位ArkTS卡片白屏问题？

ArkTS卡片白屏问题定位请参考[服务卡片显示问题定位指导](https://developer.huawei.com/consumer/cn/forum/topic/0202182083369423556)

## ArkTS卡片适配深色模式

当前系统存在深浅色两种显示模式，为了给用户更好的使用体验，保障卡片与页面视觉体验一致性，ArkTS卡片支持适配深浅色模式，具体请参考[应用深浅色适配](ui-dark-light-color-adaptation.md)。

## 导入particleAbility、audio、camera、media、backgroundTaskManager模块导致应用崩溃问题

### 问题现象

导入particleAbility、audio、camera、media、backgroundTaskManager后应用崩溃，FaultLog指向相关调用行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/_8SvUUJZSOyWOv-EqKPTww/zh-cn_image_0000002806145606.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=06E22F66A12B9F1C51FDEAC643B777A8272C1AEA7D7F7F314BE0599ACBB6C27F)

报错对应的代码行如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/4qbldOW7QPyCrPslJZV0vA/zh-cn_image_0000002834385363.png?HW-CC-KV=V1&HW-CC-Date=20261215T145716Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC9F95AC00D17183FF5A36922BEB5B31F4EC70E6041F99F4865D82BA9C065F90)

### 原因

ArkTS卡片的FormExtensionAbility不支持加载上述模块，参考[@ohos.app.form.FormExtensionAbility](../harmonyos-references/js-apis-app-form-formextensionability.md)。强行加载得到的对象是undefined，使用时就会产生JS crash。

### 解决措施

检查 FormExtensionAbility 的导入链，将涉及上述模块的文件与 ArkTS 卡片使用的文件拆分，避免被 FormExtensionAbility 加载。
