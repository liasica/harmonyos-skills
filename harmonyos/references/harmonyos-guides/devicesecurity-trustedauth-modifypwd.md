---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/devicesecurity-trustedauth-modifypwd
title: 修改数字盾密码
breadcrumb: 指南 > 系统 > 安全 > Device Security Kit（设备安全服务） > 数字盾服务 > 数字盾密码管理 > 修改数字盾密码
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:24+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:6ca6e4c32b8924eca714e4c3182f8a4e5c788627ff96f9d7e645b79be4354348
---

## 场景介绍

激活数字盾后，用户可在完成旧密码认证后，修改数字盾密码信息。

## 约束与限制

本功能在6.1.1(24)之前版本仅支持Phone；6.1.1(24)及之后版本，新增支持具备TUI能力的PC/2in1、具备TUI能力的Tablet。可通过接口[checkConfirmUITextFormat](../harmonyos-references/devicesecurity-trusted-auth-api.md#trustedauthenticationcheckconfirmuitextformat)查询设备是否具备TUI能力。不支持的设备在调用数字盾服务相关业务接口时，返回错误码1019100016。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/k4kEXshQQQ2FnVcMQCtDqA/zh-cn_image_0000002806145696.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145724Z&HW-CC-Expire=31536000000&HW-CC-Sign=3711298CD5F2D8A20E44EAAE0DF4EACB8BD2DC675AC79136DA16C32EBCEA4A74)

## 接口说明

接口及使用方法请参见[API参考](../harmonyos-references/devicesecurity-trusted-auth-api.md)。

| 接口名 | 描述 |
| --- | --- |
| [modifyTrustedAuthenticationPwd](../harmonyos-references/devicesecurity-trusted-auth-api.md#trustedauthenticationmodifytrustedauthenticationpwd)(challenge: Uint8Array, pwdInfo: PasswordInfo, authID: bigint, label: TUILable): Promise<AuthToken> | 修改数字盾密码。 |

## 修改数字盾密码界面介绍

如图1、图2为修改数字盾密码时对应的TUI界面示例，用户需使用旧密码认证通过后，方可设置新密码。密码认证失败时，剩余认证次数减1，当剩余认证次数为0时，则锁定数字盾服务。新密码长度、对应TUI应用图标以及当前企业开发者应用场景说明均由开发者调用接口时传入。

**图1** 旧密码认证

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/KcrvTr2tSiSiWEQT5-FV-w/zh-cn_image_0000002834385453.png?HW-CC-KV=V1&HW-CC-Date=20261215T145724Z&HW-CC-Expire=31536000000&HW-CC-Sign=048D5B169C0DC30FA32A656F93C6C6966BFDCD20BC5540FAF3AD3DCCE2165DF0)

**图2** 新密码设置

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/xeIxhEgMROy8N_gdF3ogWw/zh-cn_image_0000002805985764.png?HW-CC-KV=V1&HW-CC-Date=20261215T145724Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB6BFF68625A4B400D3E4D15FAF265FE07A02FA68188C3E397D79DC4BC1F55CA)

## 开发步骤

1. 导入huks 、trustedAuthentication 和相关依赖模块。

   ```typescript
   import { resourceManager } from '@kit.LocalizationKit'
   import { huks } from '@kit.UniversalKeystoreKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   import { trustedAuthentication } from '@kit.DeviceSecurityKit';
   import { cryptoFramework } from '@kit.CryptoArchitectureKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { common } from '@kit.AbilityKit';
   ```
2. 修改密码前，需从服务器获取当前账号在[设置数字盾密码](devicesecurity-trustedauth-setpwd.md)时获取的authID。
3. 参考密钥管理服务提供的[签名/验签指导](huks-signing-signature-verification-arkts.md)，初始化签名会话。
4. 调用数字盾服务修改密码接口，发起数字盾密码修改申请。

   ```typescript
   async ModifyPwd(challenge: Uint8Array, assetName: string): Promise<trustedAuthentication.AuthToken> {
     try {
       const passwordInfo: trustedAuthentication.PasswordInfo = {
         pwdType: trustedAuthentication.PasswordType.PASSWORD_TYPE_DIGITAL,
         pwdMaxLength: 10,
         pwdMinLength: 6,
         maxAuthFailCount: 6
       };
       let resArray: Uint8Array = await AssetUtils.QueryDataFromAssetStore(assetName);
       let credentialID: bigint = CryptoUtils.uint8ArrayToBigInt(resArray); // 实际填充为从服务器获取到的账号对应的credentialID值
       const context = AppStorage.get('context') as Context;
       const buffer: ArrayBuffer = await CryptoUtils.ImportImage(); // 获取应用要在TUI界面展示的logo图片
       const label: trustedAuthentication.TUILable = {
         image: buffer,
         title: context.resourceManager.getStringSync($r('app.string.ModifyShield').id)
       }
       const authInfo =
         await trustedAuthentication.modifyTrustedAuthenticationPwd(challenge, passwordInfo, credentialID, label);
       hilog.info(0x0000, 'testTag', 'Modify Shield Success：', authInfo.authToken);
       return authInfo;
     } catch (error) {
       hilog.error(0x0000, 'testTag', 'Modify Shield Fail：', error);
       throw new Error('Modify Shield Fail：' + (error as BusinessError).message);
     }
   }
   ```
5. 参考密钥管理服务提供的[签名/验签指导](huks-signing-signature-verification-arkts.md), 对通过修改密码获取到的authToken数据进行签名，并结束会话。
