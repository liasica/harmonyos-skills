---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/devicesecurity-trustedauth-verifybypwd
title: 交易信息密码认证
breadcrumb: 指南 > 系统 > 安全 > Device Security Kit（设备安全服务） > 数字盾服务 > 交易信息密码认证
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:24+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:bb0713e080d70a927769f8271f4539d7893093f9890aa8604d2005496ec857b3
---

## 场景介绍

在交易信息密码认证场景中，可以利用创建的数字盾密码对交易信息进行认证，可通过密钥管理服务提供的签名认证功能来确认交易内容是否被篡改，以确保整个交易过程的安全性。

## 约束与限制

本功能在6.1.1(24)之前版本仅支持Phone；6.1.1(24)及之后版本，新增支持具备TUI能力的PC/2in1、具备TUI能力的Tablet。可通过接口[checkConfirmUITextFormat](../harmonyos-references/devicesecurity-trusted-auth-api.md#trustedauthenticationcheckconfirmuitextformat)查询设备是否具备TUI能力。不支持的设备在调用数字盾服务相关业务接口时，返回错误码1019100016。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/R8M-t9jsSwu_dk_6o1MoFw/zh-cn_image_0000002834385455.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145724Z&HW-CC-Expire=31536000000&HW-CC-Sign=05343440ABC4D4AC97EF63062CECD81C8D74A0F45A9042CC237A8D867EDB084C)

## 接口说明

接口及使用方法请参见[API参考](../harmonyos-references/errorcode-devicesecurity-trusted-auth.md)。

| 接口名 | 描述 |
| --- | --- |
| [procContentAuthentication](../harmonyos-references/devicesecurity-trusted-auth-api.md#trustedauthenticationproccontentauthentication)(challenge: Uint8Array, authID: bigint, authMsg: AuthReqParams, label: TUILable): Promise<AuthToken> | 交易信息处理接口。 |

## 交易信息密码认证界面介绍

如图1、图2、图3为手机端使用数字盾密码进行交易认证时对应的TUI界面示例，其中交易信息密码认证分为两种场景：

1. 当用户交易信息不超过6行时，则以下图1中无翻页形式进行密码认证。
2. 当用户交易信息超过6行时，则以下图2-3中翻页形式进行密码认证，且当交易信息超过19行时，则Device Security Kit拒绝拉起TUI界面。

**图1** 无翻页密码认证

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/kBHLZNSlRfiPfcM_y7qNFA/zh-cn_image_0000002805985766.png?HW-CC-KV=V1&HW-CC-Date=20261215T145724Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4D931D5DAACC65A86DBAF8ECD186E55D2E99A7E4E4CF2B4520FCCCE72B6CAFB)

**图2** 翻页密码认证-1

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/JpzoF6azS3uji3gN4Mn0rA/zh-cn_image_0000002834465449.png?HW-CC-KV=V1&HW-CC-Date=20261215T145724Z&HW-CC-Expire=31536000000&HW-CC-Sign=10131283F777D41A25AFB8EC353773D4C9B6D9C3FBFCA1840449ACE1BE2D3B90)

**图3** 翻页密码认证-2

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/mpjsYT7pRZmMf59gHyYOFQ/zh-cn_image_0000002806145700.png?HW-CC-KV=V1&HW-CC-Date=20261215T145724Z&HW-CC-Expire=31536000000&HW-CC-Sign=C48FE90DBAA465B8E3964F002453CA5A793E240E073A4453D759D845E83237DE)

交易信息格式说明如下：

1. **带标记格式**，以key:value|flag形式，flag取值如下：

   * 0：表示不展示该行内容。
   * 1：单行截断展示（若内容超出一行则截断）。
   * 2：自动换行展示（若内容超出一行则换行）。

   如当交易信息为“收款户名：王\*\*|1”，表示key为“收款户名”， value为“王\*\*”，flag为1，该内容若超过一行则截断显示。

   **说明** 

   * 当行内出现“|”符号时，系统默认按此格式解析，若交易内容格式未全部以该格式输出，则会显示失败。
   * 若flag=1（截断模式）的key过长导致value无法显示时，则会显示失败。
2. **无标记格式**，直接输入内容（无“|”符号）。

   * 系统将完整展示所有内容，超出一行时自动换行。
3. **文本显示规格**。

   * 输入字体要求utf-8。
   * 当输入字符为生僻字时，显示\*。

如图为PC端使用数字盾密码进行交易认证时对应的TUI界面示例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/KsRKLLErTcyq9vK7mXosOQ/zh-cn_image_0000002834385457.png?HW-CC-KV=V1&HW-CC-Date=20261215T145724Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F8D01DFD9156108F80DA7409847F99374BF3C90BCD567246E873F340E92D12E)

PC场景数字盾规格说明如下：

1. **界面布局与显示**。

   * TUI界面显示在屏幕中央，背景透明区域为富执行环境（Rich Execution Environment，REE）。
2. **交互方式**。

   * 鼠标操作：当TUI界面拉起后，鼠标仅可点击REE侧界面，无法操作TUI界面。
   * 触控操作：当TUI界面拉起后，设备仅响应TUI区域内的触控操作。
   * 键盘操作：当TUI界面拉起后，用户仅可通过内置键盘输入，为确保用户使用安全性，暂不支持外置键盘输入。
3. **数字盾服务键盘使用场景规格说明**

   * TUI界面支持数字、大小写字母及 !、@ 等特殊符号输入，同样具备Backspace键删除、ESC键退出和Enter键换行或确认功能。
   * TUI运行于可信执行环境（TEE），内置键盘处于安全状态，无法对TUI界面之外的区域进行输入操作，确保敏感数据在可信执行环境中得到保护。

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
   import { util } from '@kit.ArkTS';
   ```
2. 发起交易认证前，需从服务器获取当前账号在[设置数字盾密码](devicesecurity-trustedauth-setpwd.md)时获取的authID。
3. 参考密钥管理服务提供的[签名/验签指导](huks-signing-signature-verification-arkts.md)，初始化签名会话。

   **说明** 

   * 设置签名密钥时密钥属性集合中需要指定tag: huks.HuksTag.HUKS\_TAG\_KEY\_SECURE\_SIGN\_TYPE值为huks.HuksSecureSignType.HUKS\_SECURE\_SIGN\_WITH\_AUTHINFO，即可对附加的交易信息做签名认证。

   ```typescript
   function GetEccSignProperties(): Array<huks.HuksParam> {
     // 设置签名密钥属性示例
     let properties: Array<huks.HuksParam> = [{
       tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
       value: huks.HuksKeyAlg.HUKS_ALG_ECC
     }, {
       tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
       value: huks.HuksKeySize.HUKS_ECC_KEY_SIZE_256
     }, {
       tag: huks.HuksTag.HUKS_TAG_PURPOSE,
       value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_SIGN
     }, {
       tag: huks.HuksTag.HUKS_TAG_DIGEST,
       value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
     },
       // 表示对附加的交易信息做签名认证
       {
         tag: huks.HuksTag.HUKS_TAG_KEY_SECURE_SIGN_TYPE,
         value: huks.HuksSecureSignType.HUKS_SECURE_SIGN_WITH_AUTHINFO
       }];
     return properties;
   }
   ```
4. 调用交易认证接口，发起密码认证交易申请，当用户密码认证通过后，即可获得携带交易信息hash的authToken。

   ```typescript
   async ContentVerifyByPwd(indata: string, challenge: Uint8Array,
     assetName: string): Promise<trustedAuthentication.AuthToken> {
     try {
       let resArray: Uint8Array = await AssetUtils.QueryDataFromAssetStore(assetName);
       let credentialID: bigint = CryptoUtils.uint8ArrayToBigInt(resArray); // 实际填充为从服务器获取到的账号对应的credentialID值
       const context = AppStorage.get('context') as Context;
       const buffer: ArrayBuffer = await CryptoUtils.ImportImage(); // 获取应用要在TUI界面展示的logo图片
       const reqParams: trustedAuthentication.AuthReqParams = {
         reqType: trustedAuthentication.AuthType.AUTH_TYPE_TUI_PIN,
         authContent: indata.split('\n') // 实际使用时填充为交易信息，每一行交易信息为其中的一个字符串成员
       }
       const label: trustedAuthentication.TUILable = {
         image: buffer,
         title: context.resourceManager.getStringSync($r('app.string.PINVerification').id)
       }
       const result = await trustedAuthentication.procContentAuthentication(challenge, credentialID, reqParams, label);
       hilog.info(0x0000, 'testTag', 'Pin Verification Success：', result.authToken);
       return result;
     } catch (error) {
       hilog.error(0x0000, 'testTag', 'Pin Verification Fail：', error);
       throw new Error('Pin Verification Fail：' + (error as BusinessError).message);
     }
   }
   ```
5. 参考密钥管理服务提供的[针对携带认证信息的签名/验签指导](huks-signing-signature-verification-arkts.md#eccsha256携带认证信息的签名类型), 对交易信息authToken数据进行签名验证，并结束会话。

   **说明** 

   需要注意的是，在交易认证过程中输入的交易信息格式如下：

   ```typescript
   // 示例交易信息
   authContent: ["用户：王xx", "账号：95588180804408xxxx", "交易金额：1000000000"];
   ```

   而密钥管理服务验签时的inputData信息为Uint8Array，需要将所有信息按照\n拼接，并将UTF-8信息转换为Uint8Array

   ```typescript
   function encodeUtf8(s: string): number[] {
     const encoder = new util.TextEncoder();
     const dest = new Uint8Array(s.length * 4);
     const result = encoder.encodeIntoUint8Array(s, dest);
     const encodedBytes = dest.subarray(0, result.written);
     return Array.from(encodedBytes);
   }
   ```
6. 参考密钥管理服务提供的[签名/验签指导](huks-signing-signature-verification-arkts.md), 对签名数据进行验签操作，验签通过后可完成对应账户的转账扣款。
