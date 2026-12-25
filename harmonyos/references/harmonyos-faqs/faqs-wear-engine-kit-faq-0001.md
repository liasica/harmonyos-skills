---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-wear-engine-kit-faq-0001
title: Wear Engine接入与使用常见问题
breadcrumb: FAQ > 系统开发 > 硬件 > 穿戴服务（Wear Engine Kit） > 常见问题 > Wear Engine接入与使用常见问题
category: harmonyos-faqs
scraped_at: 2026-12-26T07:54:45+08:00
doc_updated_at: 2026-12-25
content_hash: sha256:72f1142a38da3dde769fd25f90031ffea5aba7920fc34d90983bb5bccda017da
---

**Q：针对与旧版本穿戴应用通信的手机移动应用的兼容选项存在疑问？**

**A：**这里兼容的目的是让HarmonyOS NEXT手机应用与旧版本的其他平台手表应用通信（系统内部会将HarmonyOS NEXT应用包名映射为其他平台包名）。

**Q：对权限中设备能力类的各个权限有疑惑？**

**A：**权限可参考[权限说明](../harmonyos-guides/wearengine_apply.md)。

**Q：对基本信息选项有疑惑？**

**A：**说明如下：

* 智能穿戴设备与轻量级穿戴设备的区别：
  + 智能穿戴：如Watch3、Watch4系列智能表。
  + 轻量级智能穿戴：如HUAWEI WATCH GT系列、Watch D系列、Fit系列、Watch Ultimate系列。
* 是否开发在该穿戴设备上的应用？
  + 是，指的是开发手机、手表侧应用。
  + 否，指的是只开发手机侧应用。

**Q：运动表引入[Wear Engine SDK (Lite Wearable Devices)](https://developer.huawei.com/consumer/en/doc/connectivity-Library/litewearable-sdk-cn-0000001705004353)后编译报错，报错内容如下：**

```txt
>hvigor ERROR: Failed :entry:default@LegacyBuildJS...
>hvigor ERROR: Tools execution failed.
Module not found:Error: Can't resolve '@system.wearengine' in 'D:\Demo\entry\src\main\js\MainAbility\pages'
  Detail: Please check the message from tools.
>hvigor ERROR BUILD FAILED in 10 s 445 ms
```

**A：**Wear Engine SDK只支持设备类型为：Lite Wearable，将deviceType中Wearable设备类型去掉即可。

**Q：若智能表在申请Wear Engine服务时未申请佩戴状态服务，应当如何获取佩戴状态或传感器服务？**

**A：**可以参考[传感器服务](../harmonyos-guides/sensor-service-kit.md)文档。

**Q：若开发者不计划接入Wear Engine SDK，应如何通过手机应用获取穿戴设备的传感器数据？**

**A：**可以通过华为运动健康授权，调用运动健康相关接口，获取此类信息，参考[华为运动健康服务接入流程](../harmonyos-guides/health-application-access.md)。

**Q：Wear Engine Kit支持在哪些设备上使用？**

**A：**HarmonyOS手机可以使用Wear Engine Kit，其他平台手机需要确认是否能安装相匹配的运动健康App。详情参考[Wear Engine](../connectivity-Guides/service-introduction-0000000000018585.md)。

**Q：儿童手表是否支持使用Wear Engine Kit获取陀螺仪、心跳等传感器数据？**

**A：**当前儿童手表不支持Wear Engine Kit。

**Q：HarmonyOS应用申请Wear Engine权限时，是否需要先在账号服务页面创建产品并选择产品类型？是否需要填写回调地址？**

**A：**HarmonyOS应用申请Wear Engine权限不需要先在账号服务页面创建产品，也不需要填写回调地址。账号服务页面的产品类型仅面向其他平台移动应用，找不到HarmonyOS应用对应的产品类型是正常现象。HarmonyOS应用申请Wear Engine权限的前置条件为[应用开发准备](../harmonyos-guides/application-dev-overview.md)（创建项目+创建HarmonyOS应用），华为账号能力通过HarmonyOS开发者中心开放能力统一管理，对HarmonyOS应用默认开启。回调地址是其他平台特有的授权回调机制，HarmonyOS应用通过系统级Ability跳转机制完成授权回调。

**Q：其他平台手机侧应用接入Wear Engine时，在完成“其他平台应用”的创建后，需要在项目的应用配置中填写Wear Engine接入专属的回调地址，该回调地址应填写什么地址？是服务端能收到信息的地址，还是文档示例的地址？**

**A**：填写官网给出的示例地址，即Wear Engine接入专属的回调地址：https://h5hosting.dbankcdn.com/cch5/healthkit/oauth-h5/oauth-callback.html，具体可参考[注册申请账号](../connectivity-Guides/registering-applying-account-ios-0000001893544118.md)文档。

**Q：申请Wear Engine服务时，若某个文档无法填写但必须上传，如何处理？**

**A：**若该文档不涉及相关内容，可以不填写文档内容，或在申请表格中说明该文档不涉及即可。
