---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/user-authentication-kit-faq-0001
title: 指纹登录指纹变化检测与认证前确认常见问题
breadcrumb: FAQ > 系统开发 > 安全 > 用户身份认证（User Authentication） > 常见问题 > 指纹登录指纹变化检测与认证前确认常见问题
category: harmonyos-faqs
scraped_at: 2026-12-26T07:54:34+08:00
doc_updated_at: 2026-12-25
content_hash: sha256:8fed103f8b4446e87a5f95c2d8dd3d993024c15bd9a20329a6e34a14c7f36dcd
---

**Q：出于安全考虑，指纹登录功能在指纹发生变化时要禁止使用，怎么才能检测指纹的变化？**

**A**：

1. 首次使用指纹登录时，指定认证类型（[UserAuthType](../harmonyos-references/js-apis-useriam-userauth.md#userauthtype8)），调用[getEnrolledState](../harmonyos-references/js-apis-useriam-userauth.md#userauthgetenrolledstate12)接口查询用户注册凭据的状态，并将该状态储存。
2. 当调用者需要感知用户凭据变化时，取出上次存储的凭据状态，与调用getEnrolledState接口获取状态做对比，若不同则说明指纹发生变更，处理完成后更新存储凭据状态覆盖原状态。

用户凭据含两个字段credentialDigest和credentialCount，凭据对比规则如下：

* credentialDigest和credentialCount均相同，说明本机指纹未发生变化。
* credentialDigest不同，无论credentialCount是否相同，说明本机指纹有新增或变更。
* credentialDigest不变，credentialCount减小，说明本机指纹有删除。

用户认证完整代码示例请参考用户身份认证[开发步骤](../harmonyos-guides/start-authentication.md#开发步骤)。

**Q：[User Authentication Kit](../harmonyos-guides/user-authentication-kit.md)（用户认证服务）执行userIAM\_userAuth.getAvailableStatus(userIAM\_userAuth.UserAuthType.FACE, userIAM\_userAuth.AuthTrustLevel.ATL1)，提示凭据类型尚未注册，报错[12500010](../harmonyos-references/errorcode-useriam.md#section12500010-该类型的凭据没有录入)如何解决？**

**A**：该错误码一般表示没有录入对应的认证信息。可以在userAuth模块的getAvailableStatus接口中检查是否录入了该类型的凭据。如果需要录入该类型的凭据，可以通过调用start接口发起人脸认证来完成。录入认证信息可以在【设置->生物识别和密码->生物识别打开对应类型的识别能力（指纹、人脸）】设置。

**Q：[User Authentication Kit](../harmonyos-guides/user-authentication-kit.md)（用户认证服务）中的userAuth.UserAuthType.PIN仅支持切换密码校验（锁屏密码校验），不支持切换密码校验（输入的密码，通过云侧接口校验）？**

**A**：[User Authentication Kit](../harmonyos-guides/user-authentication-kit.md)（用户认证服务）是本地认证，不支持该能力。可以参考切换[自定义认证](../harmonyos-guides/apply-custom-authentication.md)。

**Q：如何在指纹认证前就确认指纹是否发生变化？**

**A**：在调用指纹前使用[getEnrolledState](../harmonyos-references/js-apis-useriam-userauth.md#userauthgetenrolledstate12)接口查询用户注册凭据的状态即可。

**Q：[User Authentication Kit](../harmonyos-guides/user-authentication-kit.md)（用户认证服务）中，认证类型的身份认证冻结状态[AuthLockState](../harmonyos-references/js-apis-useriam-userauth.md#authlockstate22)接口用于查询指定认证类型（如人脸、指纹、PIN）当前的冻结状态，包括是否被冻结、剩余尝试次数和冻结时长等信息。其中remainingAuthAttempts（剩余尝试次数，最大为5次）和lockoutDuration（冻结时长）是否支持应用侧修改？**

**A**：remainingAuthAttempts和lockoutDuration不支持应用侧修改。

1. [getAuthLockState](../harmonyos-references/js-apis-useriam-userauth.md#userauthgetauthlockstate22)是纯查询接口，API中不存在对应的设置接口（如setAuthLockState），应用无法通过任何API通道修改这两个值。
2. 这两个值由系统认证器（Authenticator）内部状态机自动管理：remainingAuthAttempts在每次认证不通过后由系统自动递减，最大为5次，当降为0时认证器进入冻结状态；lockoutDuration由系统在触发冻结时自动设置，临时冻结时为实际剩余冻结时长，永久冻结时值为PERMANENT\_LOCKOUT\_DURATION（0x7fffffff），需要PIN认证解锁。
3. 这两个值属于系统安全策略层面的参数，出于安全考虑，不允许应用侧自定义修改剩余尝试次数或冻结时长。

虽然不能直接修改这两个值，但可以通过以下方式处理冻结场景：

1. 查询冻结状态：通过getAuthLockState获取当前冻结信息，用于UI提示，查询代码示例：

   ```screen
   import { userAuth } from '@kit.UserAuthenticationKit';

   userAuth.getAuthLockState(userAuth.UserAuthType.FACE).then((state: userAuth.AuthLockState) => {
     if (state.isLocked) {
       console.info(`认证已冻结，剩余冻结时间：${state.lockoutDuration}ms`);
     } else {
       console.info(`认证未冻结，剩余尝试次数：${state.remainingAuthAttempts}`);
     }
   });
   ```
2. 跳过冻结的生物认证：在[AuthParam](../harmonyos-references/js-apis-useriam-userauth.md#authparam10)中设置skipLockedBiometricAuth为true，冻结时自动切换到其他认证方式（如PIN）。
3. 通过PIN解锁永久冻结：当lockoutDuration等于PERMANENT\_LOCKOUT\_DURATION时，引导用户通过PIN认证解锁。
4. 等待临时冻结到期：临时冻结时，提示用户等待lockoutDuration毫秒后重试。

getAuthLockState接口从API Version 22开始支持；remainingAuthAttempts仅在isLocked为false时有效；lockoutDuration仅在isLocked为true时有效。
