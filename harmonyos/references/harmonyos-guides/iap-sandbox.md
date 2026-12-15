---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-sandbox
title: 沙盒测试
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 沙盒测试
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:12+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:023809a1a2847c3403c27f168cb4710c82c17c551ff53456a72490acf05c9458
---

沙盒测试允许开发者在接入华为应用内支付调测过程中对订单进行虚拟支付。

推荐您在提交数字商品审核前、即商品处于草稿/待提交状态下，使用沙盒测试进行调测。您可以通过设置沙盒测试账户，来模拟真实环境下数字商品的交易过程，在测试期间发现问题可以及时进行修复，这样确保了在商品上架生效以后可以提供给用户稳定流畅的商品购买体验。

**说明** 

沙盒订单并非真实订单，无法在[HarmonyOS 开发者中心]->[开发者管理]->[财务结算]->[收入]->[收益结算]->[支付报表]中查询。

## 配置沙盒测试

* 添加测试账号

  在进行测试前，需要在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)的“开发者管理 > 用户与访问 > 沙盒测试账号”中添加测试账号，这些测试账号必须是真实的华为账号。开发者在接入IAP Kit沙盒测试时，需要在测试设备上登录已添加的测试账号。添加沙盒测试账号步骤如下：

  1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站，选择“开发者管理 > 用户与访问”。
  2. 选择“沙盒测试账号”，点击“新增”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/3m8gdkDFQyKjcylZRc9YCw/zh-cn_image_0000002805986442.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2D60A086B24B71A7574BF2659B76E65C5BC75B90BE022CF4AD1AAD69518EF54)
  3. 填写测试账号信息后，点击“确认”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/JhjNW5E2QjiGMFsXsEC1Cw/zh-cn_image_0000002834466125.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CC0FDDF53C732DBFBE0B43144BE632156DEA2A2445E5DD600F7BA97F9CB2955)

  **说明** 

  此配置需要5~10min才能生效。
* 构建debug签名的应用

  接入的应用必须是debug签名的应用。构建debug签名应用步骤如下：

  1. 手动签名：您需要在HarmonyOS 开发者中心中[申请调试证书](../app/agc-help-debug-cert-0000002283256797.md)、[注册调试设备](../app/agc-help-add-device-0000002283189937.md)、[申请调试Profile](../app/agc-help-debug-profile-0000002248181278.md)后，再[手动签名](ide-signing-manual.md)。
  2. 在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)的“应用管理 > 基础信息 > 基本信息”页[配置公钥指纹](../app/agc-help-cert-fingerprint-0000002278002933.md)。

## 沙盒测试能力未生效自检

如果配置的沙盒账号未生效，可参见[配置沙盒测试](iap-sandbox.md#配置沙盒测试)检查当前是否满足沙盒测试的两个条件：

* 是否已在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)添加测试账号。
* 应用是否是debug签名。

此外也可在应用中使用[isSandboxActivated](../harmonyos-references/iap-iap.md#iapissandboxactivated)接口来检查当前沙盒环境不可用的原因。

## 测试消耗型/非消耗型商品购买

在满足沙盒测试条件下，开发者调用[createPurchase](../harmonyos-references/iap-iap.md#iapcreatepurchase)接口拉起收银台，用户按照正常流程完成购买，但实际不会产生真实扣费。

* 沙盒环境下的购买流程与正式环境的购买流程一致，仍需要完成绑定付款方式，但该过程不会真实扣费。
* IAP购买成功后的收据信息[PurchaseOrderPayload](../harmonyos-references/iap-data-model.md#purchaseorderpayload)中，会携带值为"SANDBOX"的environment字段，标识此次购买为沙盒测试的记录。
* 沙盒环境下购买非消耗型商品，在确认发货之后可以再次测试购买。确认发货后该笔订单将无法通过[queryPurchases](../harmonyos-references/iap-iap.md#iapquerypurchases)接口查询返回。
* 沙盒测试拉起收银台时，会在收银台展示沙盒测试提示语，支付结果页也有沙盒环境的提示语，如下图所示。

**说明** 

如果未显示截图的提示页面，表示本次交易未进入沙盒测试环境，继续测试会实际扣费，请参照[沙盒测试能力未生效自检](iap-sandbox.md#沙盒测试能力未生效自检)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/34LkF77SRuKI8qs35H6aow/zh-cn_image_0000002806146372.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6A7279680D823152221D408D66920E475B859166B364D75390AAF0E863C4C95) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/tEEPOhYUSSuAkLWAJJR7yw/zh-cn_image_0000002834386131.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFCD3DB8FCD671E93F27AF1127DE0B374895FB064C68279A5DCCDAE996976897)

## 测试自动续期订阅商品

自动续期订阅商品的购买流程和消耗型/非消耗型商品的购买流程类似，但订阅还有其他细节场景，比如续订成功或失败，续订周期时长。为了帮助开发者快速测试应用的订阅场景，沙盒环境下的订阅续订时间会比正常情况更快，引入“时光机”概念，沙盒环境中的订阅换算时间为10秒/天。比如订阅周期为1周，商品将在首次购买成功70秒后发生续期。

* 沙盒环境下的订阅流程与正式环境的订阅流程一致，仍需要完成绑定付款方式，但该过程不会真实扣费。
* IAP扣费成功后的收据信息[PurchaseOrderPayload](../harmonyos-references/iap-data-model.md#purchaseorderpayload)中，会携带值为"SANDBOX"的environment字段，标识此次购买为沙盒测试的记录。
* 自动续期处理不需要完成真实扣款，IAP会直接返回成功。
* 在沙盒测试环境下，用户发起订阅首期会自动续期五次（累计共六期），后续需用户手动操作以恢复订阅。若同时涉及[促销场景](iap-subscription-functions.md#提供优惠)，系统将优先完成优惠周期内的自动续期，再继续进行六次续期，此场景下总续期次数为优惠周期数与六次续期之和。
* 沙盒测试拉起收银台时，会在收银台展示沙盒测试提示语，支付结果页也有沙盒环境的提示语，如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/pBQA0TCOT6SjTziWVAN2QA/zh-cn_image_0000002805986444.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=B16E2CED78CDF26B6CAB99D6F50741CA65426529A7F580C1E2A4781C2347326F) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/rSyZj6ZBTdiyNhhHnstCFg/zh-cn_image_0000002834466127.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B92E483B230E753ED715523022E00417F8E990E87B14A8A07A78FC2705CED74)

## 测试非续期订阅商品购买

在满足沙盒测试条件下，开发者调用[createPurchase](../harmonyos-references/iap-iap.md#iapcreatepurchase)接口拉起收银台，用户按照正常流程完成购买，但实际不会产生真实扣费。

* 沙盒环境下的购买流程与正式环境的购买流程一致，仍需要完成绑定付款方式，但该过程不会真实扣费。
* IAP购买成功后的收据信息[PurchaseOrderPayload](../harmonyos-references/iap-data-model.md#purchaseorderpayload)中，会携带值为"SANDBOX"的environment字段，标识此次购买为沙盒测试的记录。
* 沙盒测试拉起收银台时，会在收银台展示沙盒测试提示，结果页也有沙盒环境的标志，如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/QRtdnbN2QFeCRisy-kibqw/zh-cn_image_0000002806146374.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DDF44630E3FE289FE291141D7DF5B592EAC3EB41C63ECB94FAC4E1D81F6BD51) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/nS90x383TH6lZzOvXGE4YA/zh-cn_image_0000002834386133.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2456B11478AEDB46D20099306376F928A5CBC6A7E6403EA4C9B771E9BC785EC)

## 测试退款请求

开发者可以使用沙盒账号，针对在沙盒环境下购买商品产生的订单交易提交退款申请。该退款申请默认跳过退款审核和款项原路退回流程（沙盒环境下不真实扣费），IAP服务器会在沙盒环境中默认自动同意退款申请，同时给开发者服务器发送退款成功事件通知，以便开发者在收到退款事件通知后，测试应用内权益回收等场景。

具体操作步骤如下：

1. 在应用沙盒测试环境使用沙盒账号购买商品后，在测试设备上“手机设置 > 华为账号 > 付款与账单 > 购买记录”中会自动生成沙盒订单。
2. 点击待测试退款请求的沙盒订单，跳转至详情页面，点击“对订单有疑问”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/t2lFZJemT6OBOCVS0eoXmg/zh-cn_image_0000002805986446.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A39396B00C4901D5AAE11392E34D3B987087A90F3FA95F954348456EDEE2690)
3. 在“对订单有疑问”页面，点击“申请退款”，选择任意的退款原因和填写任意必填资料后，提交退款申请。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/3YDTfxIiQmqN8WCLs643Hg/zh-cn_image_0000002834466129.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=1214D391FB36C6C2D1DFCBB461EBE20FCA6BC55147DBC2A9971D40C7261BAED3)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/1rLg6J0RSauzUVJgE2T5MA/zh-cn_image_0000002806146376.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ADDF066597CF461D9498868362A16D576840188984CEDB321D39236AE640E2F)
4. 退款申请提交后，IAP服务器默认跳过退款审核和款项原路退回流程，自动同意该笔退款申请，同时给开发者服务器发送退款成功事件通知（NotificationSubtype：REFUND\_TRANSACTION）。如果开发者配置了沙盒环境服务器地址，则该笔通知发送至沙盒环境服务器，详情请参考“[事件通知配置](../app/parameters-0000001931995692.md)”。
5. 开发者收到退款成功事件通知后，在测试环境中模拟应用内对该沙盒账号进行权益回收等操作，以实现测试目的。

## 清除沙盒账号的购买历史记录

开发者可以清除沙盒账号的购买历史记录，以便继续使用同一个沙盒账号进行测试。清除购买历史记录后，该测试账号在沙盒环境中产生的所有商品购买记录（包括自动续期订阅和消耗型/非消耗型商品）都将被删除，删除后该账号即可在沙盒环境中重新购买自动续期订阅商品、消耗型/非消耗型商品。清除购买历史记录后无法撤销操作。此操作不会影响生产环境数据。

清除沙盒账号购买历史记录的操作步骤如下：

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)网站，选择“开发者管理 > 用户与访问”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/Eor_7jcOQk6DvBHCrYSddQ/zh-cn_image_0000002834386135.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=52F5D753C691207434E399924CA69E8DA453274831F26B4B670ACCB2F86086EE)
2. 左侧导航栏选择“沙盒测试账号”，勾选对应的测试账号，点击右上角的“清除购买历史记录”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/rCualX-SQBS8VuGD7laodw/zh-cn_image_0000002805986448.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E92F884C74CBB169B7AEF58E8F988595BE0807541B01015BD02E91CD9F0239E)
3. 在出现的提示弹窗中，点击“确认”按钮，随后该账号在沙盒环境中产生的购买历史记录将被清除，此操作无法被撤销。如果该沙盒账号的购买次数较多，则清除其购买历史记录可能需要更长时间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/xB5cVmXtTfKa1NxpqgUycQ/zh-cn_image_0000002834466131.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DE2ABAB692F061E752F331CDA8204473FA8E1F70BA3EE76B4A069A0CB035DE6)

## 测试商品购买失败场景

在满足沙盒测试条件下，开发者调用[createPurchase](../harmonyos-references/iap-iap.md#iapcreatepurchase)接口拉起收银台。如果当前应用的“中断此测试账号的购买流程”配置项已配置，则用户将会在订单确认购买后被拦截。开发者可以测试该场景下应用的错误处理流程。具体模拟购买失败操作步骤如下：

1. 开发者登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入“开发者管理 > 用户与访问 > 沙盒测试账号”，配置“[中断此测试账号的购买流程](../app/agc-help-testaccount-0000001146438651.md#section9546175114555)”。

   **说明** 

   当开发者在HarmonyOS 开发者中心中更改了“中断此测试账号的购买流程”配置，需要等待3~5分钟后可尝试进行商品购买以触发数据刷新。
2. 用户选择购买消耗型/非消耗型/非续期订阅型/自动续期订阅型商品，按照正常流程进行拉起收银台下单。
3. 当用户确认购买后将会收到“服务暂不可用，请稍后重试”的错误提示，而开发者应用将会收到“[1001860056 用户交易被拒绝](../harmonyos-references/errorcode-iap.md#section1001860056-用户交易被拒绝)”的错误。

   **说明** 

   若购买结果与预期不一致，可尝试等待1分钟后继续购买。

## 测试自动续期订阅型商品续期失败场景

在满足沙盒测试条件下，当沙盒用户已购买自动续期订阅型商品，则开发者可以在HarmonyOS 开发者中心中配置“中断此测试账号的购买流程”，模拟沙盒用户续期失败的场景。当沙盒用户持续地续期失败后订阅将会过期，IAP服务器将会向开发者服务器发送用户订阅过期的通知，开发者在收到订阅过期事件通知后，可测试应用内权益回收等场景。

具体操作步骤如下：

1. 沙盒用户按照正常流程购买自动续期订阅型商品。
2. 开发者登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入“开发者管理 > 用户与访问 > 沙盒测试账号”，点击账号，在编辑页面勾选“[中断此测试账号的购买流程](../app/agc-help-testaccount-0000001146438651.md#section9546175114555)”，点击“确认”。

   **说明** 

   当开发者在HarmonyOS 开发者中心中更改了“中断此测试账号的购买流程”配置，需要等待3~5分钟后可尝试进行商品购买以触发数据刷新。
3. 在测试设备上“系统设置-->华为账号->付款与账单->订阅->订阅详情”，预期会出现用户订阅续期异常的提示。
