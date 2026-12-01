---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-3
title: 一键登录场景下无法获取到匿名手机号如何解决
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > Account Kit常见问题 > 一键登录场景下无法获取到匿名手机号如何解决
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:26+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:166e476b380d9b491ec41ecaf4d930d09a56f9c7b3e6542d045c0c27ab8708e3
---

在华为账号一键登录场景下无法获取到匿名手机号时，建议通过以下步骤排查解决：

1. 当开发者开启了[代码混淆](source-obfuscation-guide.md)时，为了防止quickLoginAnonymousPhone（匿名手机号）属性在release包中被混淆，请在调用“获取匿名手机号”方法所在工程模块的混淆文件obfuscation-rules.txt中添加如下配置：

   ```typescript
   # 开发者开启属性混淆需要配置quickLoginAnonymousPhone属性白名单防止其被混淆
   -enable-property-obfuscation
   -keep-property-name
   quickLoginAnonymousPhone
   ```
2. Wearable设备无法获取到手机号，会返回错误码[1001500003 不支持该scopes或permissions](../harmonyos-references/errorcode-account-kit.md#section1001500003-不支持该scopes或permissions)。
3. 华为账号未绑定手机号，该异常场景应用需要展示其他登录方式。
4. 使用华为账号一键登录服务的账号必须是中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）华为账号，否则会返回错误码[1001500003 不支持该scopes或permissions](../harmonyos-references/errorcode-account-kit.md#section1001500003-不支持该scopes或permissions)。
5. 确认是否在HarmonyOS 开发者中心的[应用管理](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/app)中申请华为账号一键登录权限。图示为未申请状态，未申请将返回错误码[1001502014 应用未申请scopes或permissions权限](account-faq-2.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/xP3YS6A_QlO3ff5_0ZfS5w/zh-cn_image_0000002826512477.png?HW-CC-KV=V1&HW-CC-Date=20261201T092026Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D03478EB1DB8BAB799B0DAB9F092E10C795BD6620DC3D3FE6E9F0A54D75718E)
6. 申请的华为账号一键登录权限待审批或待生效，**权限申请后需要25小时后生效或将调试设备的系统时间向后调整25小时后重试。**
7. 权限申请成功后，确认scope参数是否传入的是quickLoginAnonymousPhone，详情可参考一键登录[客户端开发](account-phone-unionid-login.md#客户端开发)。

   ```typescript
   // 创建授权请求，并设置参数
   const authRequest = new authentication.HuaweiIDProvider().createAuthorizationWithHuaweiIDRequest();
   // 获取匿名手机号需传quickLoginAnonymousPhone这个scope，传参之前需要先申请“华为账号一键登录”权限，否则会返回1001502014错误码
   authRequest.scopes = ['quickLoginAnonymousPhone'];
   ```
