---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-single-access
title: 单机游戏登录
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 基础游戏服务（必选） > 游戏登录 > 单机游戏登录
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:39+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:8d5ccf437866ea8b119a84f1c9fcf6b3c6bfe5d428014c9fdbdf5890d6de8aac
---

单机游戏是指数据本地化存储，不依赖服务器的游戏。

单机游戏接入基础游戏服务后，支持玩家使用华为账号快速进入游戏，且单机游戏的华为账号实名认证、未成年人防沉迷功能由基础游戏服务实现。

## 开发准备

### 创建游戏

在华为应用市场发布游戏，要求前往AppGallery Connect创建游戏类应用，具体操作请参见[创建HarmonyOS应用](../app/agc-help-create-app-0000002247955506.md)。其中：

* “应用类型”：选择“HarmonyOS应用”。
* “应用分类”：选择“游戏”。

**说明** 

用于正式上架的游戏包名建议不要包含test、dev等信息。

### 申请版署实名认证

按照版署《关于开展网络游戏防沉迷实名认证系统接口对接工作的通知》，各游戏出版运营企业均要求在2021年6月1日前完成接入[网络游戏防沉迷实名认证系统](https://wlc.nppa.gov.cn/fcm_company/index.html#/login?redirect=/)，并获取“bizID（游戏备案识别码）”，再将bizID配置到AppGallery Connect，华为将为游戏自动对接国家新闻出版署的实名认证系统并开启强制实名认证，开发者无需进行额外的开发。具体操作请参见[版署实名认证申请](../app/game-center-next-identification-applyfor-0000002660208647.md)。

### 生成签名证书

数字证书和Profile文件等签名信息可以确保游戏的完整性：

* 调试阶段，配置签名信息的具体操作请参见[配置调试签名](ide-signing.md)。若使用自动签名，请正确关联注册应用。
* 发布阶段，配置签名信息的具体操作请参见[发布应用](ide-publish-app.md)。

### 配置签名证书指纹

若游戏最低支持的API版本为6.0.0(20)及之后版本，则无需配置签名证书指纹。若游戏最低支持的API版本为5.1.1(19)及之前版本，请配置签名证书指纹。

AppGallery Connect会自动生成证书对应的公钥信息，并计算出对应的SHA256指纹。开发者前往AppGallery Connect获取并配置SHA256指纹，且每个游戏至多添加4个签名证书指纹，配置签名证书指纹的具体操作请参见[配置公钥指纹](../app/agc-help-cert-fingerprint-0000002278002933.md)。

**说明** 

请在调试阶段添加调试证书对应的指纹，在发布阶段添加发布证书对应的指纹。

### 配置APP ID和Client ID

若游戏最低支持的API版本为6.0.0(20)及之后版本，则无需配置APP ID和Client ID。若游戏最低支持的API版本为5.1.1(19)及之前版本，请按照如下步骤配置APP ID和Client ID。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，在“开发与服务”下选择项目及项目下的游戏，获取“应用”下的APP ID和Client ID。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/nFqGdKnMRvqcP_FP2uppnQ/zh-cn_image_0000002801148120.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=305C832B417F22B63A7014C1C03888704BB5CC42F6430685E451CD8C660F439F)
2. 在工程的entry模块module.json5文件中，新增metadata并配置client\_id和app\_id，同时新增requestPermissions以配置网络权限。如下所示：

```json5
{
  "module": {
    "name": "entry",
    "type": "entry",
    "description": "$string:module_desc",
    "mainElement": "EntryAbility",
    "deviceTypes": [
      // ...
    ],
    // ...
    "pages": "$profile:main_pages",
    "abilities": [
      // ...
    ],
    "requestPermissions": [
      {
        "name": "ohos.permission.INTERNET" // 配置网络权限
      },
      // ...
    ],
    "metadata": [ // 配置如下信息
      {
        "name": "client_id",
        "value": "xxx" // 配置为前面步骤中获取的Client ID
      },
      {
        "name": "app_id",
        "value": "xxx" // 配置为前面步骤中获取的APP ID
      }
    ]
  }
}
```

### 配置APP ID映射关系

为了实现HarmonyOS 5.0及以上系统与HarmonyOS 4及以下系统间的游戏资产互通，开发者在上架游戏前，需要配置APP ID映射关系。

开发者需在配置映射关系时确保HarmonyOS 4及以下游戏的玩家标识类型（playerId/openId）准确无误，以保障数据继承的准确性。

若APP ID映射关系缺失或配置错误，可能导致账号资产无法互通。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，在“开发与服务”下选择项目及项目下的游戏，左侧菜单选择“构建 > 游戏服务”，在右侧点击“新增配置”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/PngXEqE7RaCv9EEKaL5SKw/zh-cn_image_0000002829707975.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5BE7F9A07C98A6C9DE0C39978FC1EC1C1BB15EC0B72FBD180DAAF6EA6180A18)
2. 在弹出的“新增配置信息”窗口中选择HAP游戏和APK游戏，完成后点击“下一步”。

   **说明** 

   请正确配置HAP游戏与APK游戏的映射关系。若开发者配置错误类型的游戏，将有提示框提示重新选择游戏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/jdhM7_ugTJqaZyTLVRMP6g/zh-cn_image_0000002829747917.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=30FDB0BB8A204AFC4DAFDF98A551AE3A5D26B3DD56F460FA2D7C453ABFFDFE6A)

   | 信息项 | 说明 |
   | --- | --- |
   | HarmonyOS 5.0及以上游戏 | 请选择待上架的HAP游戏。 |
   | HarmonyOS 4及以下游戏 | 请选择已上架或待上架的APK游戏。 |
3. 在弹出的窗口中继续填写信息，完成后点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/TOGDXwUPSjODVLQVhuqodg/zh-cn_image_0000002801308064.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2D936C0932B02389BA61E6CAB3AFD09F0B485F4A550E61653390C8BCE5A62BB)
4. （可选）填写开发者服务器的回调地址，完成后点击“确定”提交APP ID映射关系的审批申请。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/j4YTzYggSm66aunQnqqakA/zh-cn_image_0000002801148122.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E800BA77A24EB218B2BB7CCD3905B1129FCC0216721D1A7D9F62BDCBC5B2E56)
5. 若出现异常情况（例如在架状态不符合要求），将在提示框以红字提醒，建议点击“取消”并重新配置映射关系。若忽略异常情况点击“确定”继续提交申请，可能会造成映射关系审批不通过。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/66_tlUkqT9uuLHIC6skn-g/zh-cn_image_0000002829707977.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=E03C1EEF2FA1D71C21BDAC59C3FBA8EC2C99C5C94FA44233CB1A4C2B43816B8B)
6. 提交申请后，华为工作人员完成审核需要1-3个工作日，请耐心等待。

   APP ID映射关系生效后如需重新配置，请先提交映射关系的删除申请。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/kVzRf6kWTJ6AgjBOv10cQA/zh-cn_image_0000002829747919.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E5719CA7204E3BD18D12841CB272C1AAD3852CA502C47DA405889841E1E8896)

   配置/删除APP ID映射关系的审核结果将通过互动中心或邮件进行通知。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/RnN86HIuToWwFaIwGyFS0A/zh-cn_image_0000002801308066.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AA2539CE2E9CE82E9D74D7B123E3B788E3F5FE14C682E7206C27D41B96BA4A3)

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/JGdyjjmXRoOBoQmkdvW6iA/zh-cn_image_0000002829747925.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C60B36E685A4AFF77C9CA3F796022568CEF2C68F566ECD77F2DDCA22E7D38A2)

1. 玩家启动游戏。
2. 游戏调用[init()](../harmonyos-references/gameservice-gameplayer.md#gameplayerinit-1)接口初始化Game Service Kit。初始化后，弹出华为游戏服务与隐私的声明窗口，玩家确认同意后，则继续往下执行。
3. 游戏调用[unionLogin()](../harmonyos-references/gameservice-gameplayer.md#gameplayerunionlogin)接口，要求showLoginDialog参数为false，thirdAccountInfos参数传空数组。
4. 游戏顶部弹出欢迎横幅，并向游戏返回accountName（选择华为账号登录返回值为hw\_account）、accountIdentifier（选择华为账号登录返回值为hw\_account）、gamePlayerId等信息。
5. 调用[verifyLocalPlayer()](../harmonyos-references/gameservice-gameplayer.md#gameplayerverifylocalplayer)接口，对用户设备登录的华为账号进行如下合规校验。合规校验通过后，玩家进入游戏。

   1. 若玩家未完成实名认证，[verifyLocalPlayer()](../harmonyos-references/gameservice-gameplayer.md#gameplayerverifylocalplayer)接口自动弹出实名认证窗口要求玩家进行实名认证。
   2. 若玩家账号实名认证为未成年人，[verifyLocalPlayer()](../harmonyos-references/gameservice-gameplayer.md#gameplayerverifylocalplayer)接口将自动检测未成年人的游戏时间。若玩家不在指定时间内登录游戏，将强制玩家退出游戏并返回[1002000006](../harmonyos-references/errorcode-gameservice.md#section1002000006-玩家未成年并且当前不在可游戏时间)错误码。

## 接口说明

具体API说明请详见[接口文档](../harmonyos-references/gameservice-gameplayer.md)。

| 接口名 | 描述 |
| --- | --- |
| [init](../harmonyos-references/gameservice-gameplayer.md#gameplayerinit-1)(context: common.UIAbilityContext, callback: AsyncCallback<void>): void | 游戏启动时，需要对Game Service Kit进行初始化。在调用其他API接口前，必须先调用此API接口。使用callback异步回调。 |
| [unionLogin](../harmonyos-references/gameservice-gameplayer.md#gameplayerunionlogin)(context: common.UIAbilityContext, loginParam: UnionLoginParam): Promise<UnionLoginResult> | 登录接口，通过Promise对象获取返回值。 |
| [verifyLocalPlayer](../harmonyos-references/gameservice-gameplayer.md#gameplayerverifylocalplayer)(context: common.UIAbilityContext, thirdUserInfo: ThirdUserInfo): Promise<void> | 合规校验接口，校验当前设备登录的华为账号的实名认证、游戏防沉迷信息，通过Promise对象获取返回值。 |

## 开发步骤

### 导入模块

导入Game Service Kit模块及相关公共模块。

```typescript
import { gamePlayer } from '@kit.GameServiceKit';
import { common } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';
```

### 初始化

调用[init()](../harmonyos-references/gameservice-gameplayer.md#gameplayerinit-1)接口初始化Game Service Kit。

**说明** 

* 调用接口时严格要求继承UIAbility，并且获取上下文的时机是onWindowStageCreate生命周期中页面加载成功后。
* 要求游戏先成功调用初始化[init()](../harmonyos-references/gameservice-gameplayer.md#gameplayerinit-1)接口后再调用其他接口，否则将导致审核被驳回。

```typescript
onWindowStageCreate(windowStage: window.WindowStage) {
  windowStage.loadContent('pages/Index', (err, data) => {
    try {
      gamePlayer.init(this.context, () => {
        hilog.info(DOMAIN, TAG, `Succeeded in initializing.`);
      });
    } catch (error) {
      let err = error as BusinessError;
      hilog.error(DOMAIN, TAG, `Failed to init. Code: ${err.code}, message: ${err.message}`);
    }
  });
}
```

初始化后，游戏弹出华为游戏服务与隐私的声明窗口，用户同意签署，则继续往下执行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/STPpyKBFTv-ArOjAcu-4NQ/zh-cn_image_0000002829747921.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=47BB6C3FF2D927F9BFE8755336C14FF5EE1808FFDF41D077E53BD3935CA77814)

若当前华为账号同意过华为游戏服务与隐私的声明，后续使用该华为账号登录的游戏将不再弹出该窗口。

### 登录游戏

调用[unionLogin()](../harmonyos-references/gameservice-gameplayer.md#gameplayerunionlogin)接口登录游戏。

**说明** 

在本文档的示例中，通过this.context来获取UIAbilityContext，其中this代表继承自UIAbility的UIAbility实例。如需要在界面中使用UIAbilityContext提供的能力，请参见[获取UIAbility的上下文信息](uiability-usage.md#获取uiability的上下文信息)。

```typescript
let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
let thirdAccountInfo1: gamePlayer.ThirdAccountInfo = {
  'accountName': '游友账号登录', // 游戏官方账号在联合登录面板上的显示名称。建议传入具体的“xx账号登录”、“xx通行证登录”等，例如“游友账号登录”，不建议使用“官方账号登录”等容易有歧义的账号名称。若游戏存在多语言版本，需要开发者自行判断语种并传入当前语种对应的账号名称
  'accountIcon': $r('app.media.icon'), // 游戏官方账号图标资源信息，图标大小总和不能超过35KB
  'accountIdentifier': 'testIdentifier1', // 当前账号的唯一标识符，此标识符用来标识账号并在登录结果处理中用于判断识别玩家选择的账号
  'isOnTop': true // 当前账号是否置顶显示，且仅会置顶第一个传入true的账号
};
let request: gamePlayer.UnionLoginParam = {
  showLoginDialog: false, // 是否弹出联合登录面板。true表示强制弹出面板，false表示优先使用玩家上一次的登录选择，不弹出联合登录面板。首次登录或切换账号时请传true，非首次登录请传false
  thirdAccountInfos: [
    thirdAccountInfo1// 若游戏无官包或无官方账号体系，请传空数组
  ]
};
try {
  gamePlayer.unionLogin(context, request).then((result: gamePlayer.UnionLoginResult) => {
    this.logtext = `Succeeded in unionLogin: ${result?.accountName}`;
    hilog.info(DOMAIN, TAG, `Succeeded in unionLogin: ${result?.accountName}`);
  }).catch((error: BusinessError) => {
    this.logtext = `Failed to unionLogin. Code: ${error.code}, message: ${error.message}`;
    hilog.error(DOMAIN, TAG, `Failed to unionLogin. Code: ${error.code}, message: ${error.message}`);
  });
} catch (error) {
  let err = error as BusinessError;
  this.logtext = `Failed to unionLogin. Code: ${err.code}, message: ${err.message}`;
  hilog.error(DOMAIN, TAG, `Failed to unionLogin. Code: ${err.code}, message: ${err.message}`);
}
```

用户完成登录流程后，游戏顶部弹出欢迎横幅，并向游戏返回accountName（华为账号登录返回值为hw\_account）、gamePlayerId等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/XTiA4GE1SrWZUBzGOJkvHg/zh-cn_image_0000002801308068.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E0C0561E40159767A6AA4F70A8CB090E96C347AB96BB06918385B5CE31FF807)

### 合规校验

调用[verifyLocalPlayer()](../harmonyos-references/gameservice-gameplayer.md#gameplayerverifylocalplayer)接口对用户设备登录华为账号的实名认证和未成年人防沉迷进行合规校验，校验通过后，玩家进入游戏。

**说明** 

在本文档的示例中，通过this.context来获取UIAbilityContext，其中this代表继承自UIAbility的UIAbility实例。如需要在界面中使用UIAbilityContext提供的能力，请参见[获取UIAbility的上下文信息](uiability-usage.md#获取uiability的上下文信息)。

```typescript
let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
// ThirdUserInfo是使用游戏官方账号登录游戏的玩家合规信息，接入华为账号登录时无需传入该信息，但在接入游戏官方账号登录时要求传入相关信息
let request: gamePlayer.ThirdUserInfo = {
  thirdOpenId: 'XXXXXXX', // 游戏官方账号ID，接入华为账号登录时传空
  isRealName: true // 玩家是否实名，该值为true时表示已实名，为false时表示未实名，接入华为账号登录时不传该字段
};
try {
  gamePlayer.verifyLocalPlayer(context, request).then(() => {
    this.logtext = `Succeeded in verifying.`;
    hilog.info(DOMAIN, TAG, `Succeeded in verifying.`);
  }).catch((error: BusinessError) => {
    this.logtext = `Failed to verify. Code: ${error.code}, message: ${error.message}`;
    hilog.error(DOMAIN, TAG, `Failed to verify. Code: ${error.code}, message: ${error.message}`);
  });
} catch (error) {
  let err = error as BusinessError;
  this.logtext = `Failed to verify. Code: ${err.code}, message: ${err.message}`;
  hilog.error(DOMAIN, TAG, `Failed to verify. Code: ${err.code}, message: ${err.message}`);
}
```

华为账号的实名认证、未成年人防沉迷由基础游戏服务实现，华为账号的支付合规控制（例如未成年人支付限额）由IAP Kit（应用内支付服务）实现。

| 合规校验 | 校验项 | 国家政策 | 解决方案 |
| --- | --- | --- | --- |
| 华为账号实名认证 | 校验用户设备登录的华为账号是否已实名认证。 | 根据相关法律法规要求，所有网络游戏玩家必须使用真实有效身份信息注册并登录网络游戏。 | 若玩家使用未实名认证的华为账号登录游戏时，基础游戏服务向玩家弹出实名认证窗口，要求玩家进行实名认证。若玩家取消实名认证，则返回[1002000004](../harmonyos-references/errorcode-gameservice.md#section1002000004-实名认证返回强制实名但用户取消或需要强制实名但没有实名)错误码。 |
| 未成年人防沉迷 | 校验已实名认证为未成年人的华为账号是否在规定时间内登录游戏。 | 根据国家新闻出版署的最新规定，所有网络游戏企业仅可在周五、周六、周日和法定节假日每日20时至21时向未成年人提供1小时网络游戏服务，其他时间均不得以任何形式向未成年人提供网络游戏服务。 | - 已实名认证为未成年人的华为账号在规定时间内登录游戏，当游戏进行到晚上21时，基础游戏服务会弹窗提示玩家已到游戏时间，强制玩家退出游戏并返回[1002000006](../harmonyos-references/errorcode-gameservice.md#section1002000006-玩家未成年并且当前不在可游戏时间)错误码。  - 已实名认证为未成年人的华为账号在非规定游戏时间内登录游戏，基础游戏服务会弹框提示玩家不允许游戏，强制玩家退出游戏并返回[1002000006](../harmonyos-references/errorcode-gameservice.md#section1002000006-玩家未成年并且当前不在可游戏时间)错误码。 |
| 未成年人支付限额 | 校验已实名认证为未成年人的华为账号是否限额付费。 | 根据国家新闻出版署的最新规定，网络游戏企业不得为未满8周岁的用户提供游戏付费服务。同一网络游戏企业所提供的游戏付费服务，8周岁以上未满16周岁的用户，单次充值金额不得超过50元人民币，每月充值金额累计不得超过200元人民币；16周岁以上未满18周岁的用户，单次充值金额不得超过100元人民币，每月充值金额累计不得超过400元人民币。 | 已实名认证为未成年人的华为账号在游戏内超额付费，IAP Kit会弹窗提示消费金额超出限制。  用户在使用华为应用内支付时，华为会自动根据国家新闻出版署的要求进行支付限额控制，开发者无需处理。 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/jUopcEM-T5C5Wd682TEXMQ/zh-cn_image_0000002829707981.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3624334C5017B20F273117A63C17F8592EF6E739C6C2CB98F3299F04B5922C8)
