---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/payment-kit-faq-0003
title: 华为支付商户号无效与商户类型问题排查
breadcrumb: FAQ > 应用服务开发 > 华为支付服务（Payment Kit） > 常见问题 > 华为支付商户号无效与商户类型问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:00+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:11e5d29e67dad4e4fc6c080af0730d38bdc886ab5bdd6ada2b34b4d60bf68ea8
---

**Q：接入华为支付服务，调用预下单接口返回“40000-INVALID\_MERCNO-无效的商户号”，如何解决？**

**A**：出现该问题通常是因为开发者的商户是平台类商户或者服务商商户，而在应用服务端预下单接口调用时是按照直连商户的方式去接入造成的，可以按照如下两个步骤进行排查：

1. 商户类型分为三种：直连商户、平台类商户和服务商商户：
   * 直连商户：直接与华为支付对接，使用华为支付服务的经营主体，直接向用户提供商品或服务。
   * 平台类商户：面向为商品交易或服务提供线上撮合与管理平台的商户，华为支付为其提供的支付与结算解决方案，平台接入华为支付后，平台上的商家（称为“子商户”）可入驻华为支付，然后提供商品或服务。
   * 服务商商户：作为华为支付与商户之间的连接桥梁，由其推荐入网的商户称为“特约商户”不可直接发起交易，需关联特约商户的商户号。

     商户类型在申请商户号时由开发者自行选择，开发者若不清楚商户类型可登录[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)，进入【账户中心】->【账户设置】->【商户主体信息】->【商户号设置】页面查看商户号信息。具体可看参考：[申请接入时如何选择合作身份](../pay-docs/hwzf-hezuoshenfen-0000001725918617.md)和[华为支付商户号信息查询](../pay-docs/hwzf-shanghuhao-0000001725982508.md)。

     商户类型确认后如何绑定具体可参考文档：[直连商户/平台类商户绑定](../harmonyos-guides/payment-binding-appid-to-merc.md#直连商户平台类商户绑定)和[服务商绑定](../harmonyos-guides/payment-binding-appid-to-merc.md#服务商绑定)。
2. 直连商户预下单调用时[请求参数](../harmonyos-references/payment-prepay.md#请求参数)的Request Body传入是mercNo（商户号）参数即可。平台类商户或者服务商预下单调用时[请求参数](../harmonyos-references/payment-agent-prepay.md#请求参数)的Request Body传入的则是spMercNo（合作伙伴父商户号）和subMercNo（合作伙伴子商户号）。应用服务端预下单接口参考文档：[直连商户预下单](../harmonyos-references/payment-prepay.md)和[平台类商户/服务商预下单](../harmonyos-references/payment-agent-prepay.md)。

**Q：申请接入华为支付时商户类型选择有误如何处理？**

**A**：若在申请接入华为支付时发现商户类型选择有误，可以通过重新申请解决。在登录界面点击"申请支付商户号"，按照指引重新提交申请，并在该环节选择正确的商户类型。关于商户类型的说明可参考[申请接入时如何选择合作身份](../pay-docs/hwzf-hezuoshenfen-0000001725918617.md)。
