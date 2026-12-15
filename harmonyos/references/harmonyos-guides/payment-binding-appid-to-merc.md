---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-binding-appid-to-merc
title: 商户号绑定AppID
breadcrumb: 指南 > 应用服务 > Payment Kit（鸿蒙支付服务） > 开发准备 > 商户号绑定AppID
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:16+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:b7f6d493fec1822cecc27925ebaffe1f3ea0f7beb775217c67d20e2c37390d1d
---

**说明** 

商户号绑定AppID的商户需要通过[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)入网，详见[商户入网和获取商户号](payment-merc-regist-apply.md)。通过[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)开通[商户服务](../doccenter-distribution/open-0000001959074873.md)入网的商户暂不支持直接接入华为支付以及绑定AppID操作。

商户（以下所称商户均包含所有商户模型）后续支付交易依赖于[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)中[创建应用](../doccenter-getting-started/agc-help-create-app-0000002247955506.md)生成的AppID与商户号的关联关系。商户在请求预下单接口传递AppID入参，后续可以在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站上基于应用维度查看交易报表数据。传递AppID参数后，华为支付侧会校验商户号与传递的AppID是否匹配，如不匹配则会直接响应异常。因此，接入鸿蒙支付服务前商户需要为商户号绑定AppID，如无商户号则需要先申请，详细介绍参考[商户入网和获取商户号](payment-merc-regist-apply.md)。

AppID绑定详细可参见[AppID管理及关联](../pay-docs/hwzf-appidguanli-0000001757041165.md)。

## 基本概念

**同主体**：商户号与AppID所关联的营业主体信息一致。

**异主体**：商户号与AppID关联的营业主体信息不一致。

## 绑定AppID说明

1. 暂不支持平台子商户及特约商户发起绑定AppID申请。
2. 商户发起绑定AppID申请，异主体绑定需要商户与华为支付侧沟通申请开通异主体绑定权限（可参考[产品开通操作](payment-product-configuration.md#场景一产品开通操作)）后才可在[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)发起异主体AppID绑定操作。
3. AppID关联的营业主体与特约商户商户号或与服务商商户号关联的营业主体一致，都认为是同主体，可直接发起绑定。
4. 商户发起绑定申请后，商户应用管理员登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站才能对商户号绑定AppID进行授权（提示“主体不一致”可[参见这里](payment-faq-26.md)）。

## 直连商户/平台类商户绑定

1. 请登录[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)进入“商户中心 > 产品功能 > AppID管理 > 新增关联AppID”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/XI708noNSCOpAYQlA7xeig/zh-cn_image_0000002834466283.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB858FD530DBE61486F68BA7A9A6CB76A13DC05A7DA5B0FE7BF4F0EE2E4AA8AB)
2. 申请绑定AppID后，应用管理员登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站选择对应的项目后，完成对应的商户“授权”操作， 操作路径如下：

   * **HarmonyOS应用**：“应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 待关联商户号”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/iOm3KIttRWqOyRZjJP6XaA/zh-cn_image_0000002806146530.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DBCE7616FE9E6389681690CF34C8DC443EBE1E01E16EC37140102BFF3D6F6D9)
   * **元服务**：“应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 待关联商户号”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/VEjTjQXhS7CmStyGZTr8OA/zh-cn_image_0000002834386289.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAD106C32E2464599E2BAECA8D01C635FC90D49350E8539382362039A4C639FC)

## 服务商绑定

服务商绑定AppID涉及如下场景：

1. **服务商绑定AppID**

   服务商需要绑定服务商应用AppID可直接在华为支付商户平台发起绑定申请。
2. **服务商邀请特约商户绑定AppID**

   特约商户需要绑定特约商户应用AppID，需要服务商在华为支付商户平台发起邀请特约商户绑定AppID才可以进行绑定。

### 服务商绑定AppID

1. 服务商登录[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)进入“商户中心 > 产品功能 > AppID管理”，在“服务商绑定的AppID”页签内点击“新增关联AppID”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/qC0HEPNFTK6rHhkZY3MUyQ/zh-cn_image_0000002805986602.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DBB393E8FB54154D20EDE0C46A3901F496050998DAEA0ABB02638586F0BBD85)
2. 申请绑定AppID后，应用管理员登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站选择对应的项目后，完成对应的商户“授权”操作， 操作路径如下：

   * **HarmonyOS应用**：“应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 待关联商户号”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/vJVRQhcxQT6m3J9liHMdbA/zh-cn_image_0000002806146530.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=656B72CDF13FD89474F5B87D1AC9C9823E87F366B405C54C5B2DEFE4418F4F36)
   * **元服务**：“应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 待关联商户号”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/-mrGsNVFQnmJOXmhnrv7bQ/zh-cn_image_0000002834386289.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=3188210A4FCC874C5889F5027A711F4ECD607D0B04DBCE94BB393BCC5476ADB1)

### 服务商邀请特约商户绑定AppID

1. 服务商登录[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)进入“商户中心 > 产品功能 > AppID管理”，在“特约商户绑定的AppID”页签内根据服务商下的特约商户列表，选择特约商户发起AppID绑定申请邀请。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/wUBbW_nAQEaDX_MwU2EfKQ/zh-cn_image_0000002834466285.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=E854BB56E5AB8D2F6FEF656095948DF9DD0BD7934C5C23F99F8ACAD912935552)
2. 特约商户登录[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)进入“商户中心 > 产品功能 > AppID管理”选择“服务商为我绑定的AppID列表”中的数据，点击去确认，对服务商邀请绑定AppID进行确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Epr7xaKFTzKdR73hXvAs9Q/zh-cn_image_0000002806146532.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CDE526E40AE4B7FB7A9AF3E17312715F94803C888875F64EC1C375BC2B39069)
3. 特约商户确认绑定AppID后，应用管理员登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站选择对应的项目后，完成对应的商户“授权”操作， 操作路径如下：

   * **HarmonyOS应用**：“应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 待关联商户号”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/_uVaQX-mQY--g1Mzx95Geg/zh-cn_image_0000002806146530.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=D02E7108EA1C82FE6F08BDFBAE6D8333390B8685575353A370DAB263887F8628)
   * **元服务**：“应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 待关联商户号”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/AoAmZxm3Qr2wONUnKwIyxg/zh-cn_image_0000002834386289.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=89180B73E1249B20EC5D07C117ABE1CF775376F765C78C4067A9BC2DAC42EC0A)
