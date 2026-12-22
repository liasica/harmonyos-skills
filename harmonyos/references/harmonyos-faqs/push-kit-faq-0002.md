---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/push-kit-faq-0002
title: 鸿蒙推送版本兼容与令牌鉴权问题排查
breadcrumb: FAQ > 应用服务开发 > 消息推送服务（Push Kit） > 常见问题 > 鸿蒙推送版本兼容与令牌鉴权问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:03+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:4a1e53a83406169adbdca93ebdcbcab39bf43e08f8e08461c3b4b2546a18b7c4
---

**Q：HarmonyOS 3.x/4.x已接入过[推送服务（Push Kit）](../HMSCore-Guides/service-introduction-0000001050040060.md)，现在需要给HarmonyOS Next/5.x及之后的系统版本推送通知，应用需要如何升级适配？**

**A：**HarmonyOS Next/5.x应用升级适配Push Kit流程按客户端和服务端差异点主要在以下几个方面。

客户端：

* 开通推送服务：HarmonyOS 3.x/4.x与HarmonyOS Next/5.x应用在同一个项目中时，HarmonyOS 3.x/4.x应用接入Push Kit时已开通过推送服务，HarmonyOS Next/5.x应用无须再开通推送服务权益。但需要注意HarmonyOS Next/5.x应用除Wearable设备外，数据处理地固定为中国。
* 自分类权益：自分类权益以应用为维度，适配HarmonyOS Next/5.x仍需要开通对应权益。HarmonyOS Next/5.x及以上系统版本的自分类权益请[了解详情](../harmonyos-guides/push-apply-right.md#申请通知消息自分类权益)，HarmonyOS 3.x/4.x及以下系统版本的自分类权益请[了解详情](../HMSCore-Guides/message-classification-0000001149358835.md#section1076611477914)。

服务端：

* 基于服务账号生成的鉴权令牌：HarmonyOS Next/5.x只支持[基于服务账号生成鉴权令牌（JSON Web Token）](../harmonyos-guides/push-jwt-token.md)方式，如果之前HarmonyOS 3.x/4.x使用的是[OAuth 2.0开放鉴权（客户端模式）](../HMSCore-Guides/oauth2-0000001212610981.md#section128682386159)，需要修改鉴权生成方式。
* 调用REST API推送场景化消息：场景化消息[请求体结构](../harmonyos-references/push-scenariozed-api-request-struct.md)中，请求URL版本为V3（https://push-api.cloud.huawei.com/v3/[projectId]/messages:send）时，仅支持给HarmonyOS Next/5.x及之后的系统版本推送通知；版本为V2（https://push-api.cloud.huawei.com/v2/[projectId]/messages:send）时，仅支持给HarmonyOS 3.x/4.x的系统版本推送通知。HarmonyOS Next/5.x应用接入Push Kit时服务端开发可以参考[Push Kit服务端样例](https://gitee.com/harmonyos_samples/push-kit_-sample-code_-server-demo_-java)。
* 开发消息回执：HarmonyOS Next/5.x需要使用V2回执接口，V1接口不支持/v3/{projectId}/messages:send接口发消息回执。HarmonyOS 5及以上系统版本请查看[回执说明](../harmonyos-guides/push-msg-receipt.md)，HarmonyOS 3.x/4.x及以下系统版本请查看[回执说明](../development/HMSCore-Guides/msg-receipt-guide-0000001050040176.md)。
* HarmonyOS 开发者中心在线推送通知消息：在线测试推送消息时，HarmonyOS Next/5.x应用需要选择“推送通知（V3 Beta）”页签，HarmonyOS 3.x/4.x版本应用需要选择“推送通知（V2）”页签。

HarmonyOS 3.x/4.x与HarmonyOS Next/5.x客户端和服务端Push Kit接入均存在差异，如果您的项目之前已经基于HarmonyOS 3.x/4.x的系统接入过Push Kit，仍然需要按照HarmonyOS Next/5.x[开发流程](../harmonyos-guides/push-gettingstart.md#开发流程)重新进行开发客户端和服务端。

**Q：HarmonyOS 3.x/4.x和HarmonyOS Next/5.x使用的HarmonyOS 开发者中心账号是同一个吗，Push kit接入时使用的基于服务账号生成的鉴权令牌是账号级别的还是项目级别？**

**A：**HarmonyOS 3.x/4.x和HarmonyOS Next/5.x使用的HarmonyOS 开发者中心账号可以是同一个账号，[基于服务账号生成的鉴权令牌](../harmonyos-guides/push-jwt-token.md)是项目级别的，可以在华为开发者联盟的[API Console](https://developer.huawei.com/consumer/cn/hdc-console/#/home/api/myApi)上生成。

**Q：HarmonyOS 5基于服务账号生成鉴权令牌需要创建服务账号密钥，选择的项目中同时包含了HarmonyOS 3.x/4.x和HarmonyOS Next/5.x的应用是否会影响线上HarmonyOS 3.x/4.x应用正常推送？**

**A：**创建[服务账号密钥](../app/hdc-credential-0000002723016406.md#section3554194116341)不影响项目中HarmonyOS 3.x/4.x应用线上推送。

**Q：在HarmonyOS 开发者中心测试推送消息时提示Push Token不合法是什么原因？**

**A：**请检查是否选择了正确的推送通知页签。HarmonyOS Next/5.x应用需要选择“推送通知（V3 Beta）”页签，HarmonyOS 3.x/4.x应用需要选择“推送通知（V2）”页签。如果应用类型与页签不匹配，会导致Push Token不合法。

**Q：推送通知的REST API各版本兼容性如何？**

**A：**V1/V2在其他平台和HarmonyOS 3.x/4.x上都可以使用，V3仅支持HarmonyOS 5.0及以上版本。使用其中两个版本即可覆盖全部系统版本。

**Q：通过pushService.getToken()获取Push Token，为什么打印获取到的Push Token内容为[object Promise]？**

**A：**getToken()为Promise异步接口，需要使用异步回调方法获取返回值，示例代码参考：[获取Push Token](../doccenter-capabilities/push-get-token.md#获取push-token-1)。
