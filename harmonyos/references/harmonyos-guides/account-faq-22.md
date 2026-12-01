---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-22
title: 1001502003 输入参数值无效的可能原因和解决办法
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > Account Kit常见问题 > 1001502003 输入参数值无效的可能原因和解决办法
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:27+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:4477e3596eb72681b0165695b313fa4dbc252fa1ad866932f221cd99083d59f3
---

**问题现象**

调用接口报错1001502003 输入参数值无效。

**可能原因**

1. client\_id未配置或配置错误。
2. Profile文件无效。
3. 一键登录场景，传入的匿名手机号不正确，或是未调用授权API（[AuthorizationWithHuaweiIDRequest](../harmonyos-references/account-api-authentication.md#authorizationwithhuaweiidrequest)）获取匿名手机号。
4. 接口传参异常，如调用授权API（[AuthorizationWithHuaweiIDRequest](../harmonyos-references/account-api-authentication.md#authorizationwithhuaweiidrequest)）时scopes和permissions属性均为空。

**解决措施**

1. 在HarmonyOS 开发者中心的[应用管理](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/app)中，选择对应的应用，在“基础信息 > 基本信息”下，找到Client ID和APP ID。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/L9N_anYuRpi0zgUpYXbYIw/zh-cn_image_0000002826512481.png?HW-CC-KV=V1&HW-CC-Date=20261201T092027Z&HW-CC-Expire=31536000000&HW-CC-Sign=B44D413D4628CA4B00721EFA0EE372DB4FF9F2F1E0A43ECE2571DD6688FA8279)

   * 若Client ID和APP ID不同：请检查module type为entry的模块下module.json5中的client\_id是否配置或配置的值是否正确，参考[配置Client ID](account-client-id.md)。
   * 若Client ID和APP ID相同：可无需配置Client ID。
2. 请在HarmonyOS 开发者中心重新申请Profile文件并重新进行签名。在调试阶段，请参考[申请调试Profile](../doccenter-getting-started/agc-help-debug-profile-0000002248181278.md)，完成Profile申请并重新手动签名；在发布阶段，请参考[申请发布Profile](../doccenter-getting-started/agc-help-release-profile-0000002248341090.md)，完成Profile申请并重新手动签名。
3. 需要通过授权API（[AuthorizationWithHuaweiIDRequest](../harmonyos-references/account-api-authentication.md#authorizationwithhuaweiidrequest)）获取到匿名手机号，将其作为参数调用一键登录接口。
4. 检查[authentication](../harmonyos-references/account-api-authentication.md)相关接口参数。
