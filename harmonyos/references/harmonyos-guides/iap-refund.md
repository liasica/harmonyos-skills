---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-refund
title: 退款
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 售后 > 退款
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:33+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:6fa6d4774871cb3a66ea9e1b188793f80efd30b8a5b62416d25b15f410a32c36
---

当[用户申请退款](iap-refund.md#用户申请退款)时，对于非游戏类应用，开发者可以在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)上审核退款订单，实现用户的退款。

**说明** 

* 退款只能由用户发起，具体参见[用户申请退款](iap-refund.md#用户申请退款)。
* 对于游戏类应用，[用户申请退款](iap-refund.md#用户申请退款)后，由华为游戏运营人员审核退款，开发者可跳过此章节。

## 开发者审核退款订单

开发者使用退款管理功能，需要拥有至少一个具备退款权限的角色：账号持有者、管理员、App管理员、财务。具体可查看[添加成员账号](../app/team-account-guide-0000002735960448.md#section1674403322314)。

添加完账号后，开发者可按照以下步骤审核用户的退款订单：

1. 开发者登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，点击“应用管理”，在左上角应用卡片处选择待处理退款订单的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/87W3maJLQ4-G4TTKR3mDgA/zh-cn_image_0000002840745909.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=7323567F7F27D68F4B99EBF3748C3DC11F19F345060C98A7DD528A154B2E3B1C)
2. 在“推广运营”页签下，点击“产品运营 > 退款管理”，查看用户提交的退款申请，处理退款订单。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/Zw-tTH7bQgOPi6xbQO1lkA/zh-cn_image_0000002840625919.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB54BB82464A403CD0169F69757847DC9D6DBF80745C9ADA505782518FE8EAC6)
3. 审核或查询退款订单。

   **同意退款**：如果开发者同意退款，可在“退款金额”下输入可退款金额，点击“同意”。在弹窗中点击“确认”，即可完成退款。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/bIVhQ98wQEyNs1aPF8Jk2w/zh-cn_image_0000002812586064.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=A46BC7851214D24192A1DBA81D237F550446DC5CC9411A5E9777AD1FF4172467)

   **驳回退款**：开发者不同意退款，可点击“驳回”，输入驳回原因，点击“确认”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/-ABb9GF8QcC-V5b2hcsZPQ/zh-cn_image_0000002812746068.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=D304D48027635EF84F9482144978CFC868A9C4C252B83ED103F3ACFE860C2496)

   **退款详情页面审核退款**：开发者也可以在退款详情页面审核退款，输入退款金额后选择“同意”或“驳回”，点击提交，完成审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/xwlGfP2JSkiDb8rduegxWg/zh-cn_image_0000002840745911.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=481ECD926304063AA73EAF93D3EE3760DEFAF80E35EAB2F8563F9EE5D20051CD)

   **查询退款订单**：点击“已完成”页签，开发者可以按退款单的“申请时间”由新到旧或者由旧到新的排序，展示已处理的退款单。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/KSWFHyzUSbm0zsnQ8NeFPQ/zh-cn_image_0000002840625921.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0E7D968B7B9A833E203F44940CEAD67D40EF133C3C6EEA69B2B726AE66EA4D5)

   退款订单状态如下：

   | **序号** | **退款订单状态** | **说明** |
   | --- | --- | --- |
   | 1 | 申请已拒绝 | 开发者驳回退款订单。 |
   | 2 | 申请已通过 | 开发者同意退款订单。 |
   | 3 | 退款成功 | 开发者同意退款，且华为操作退款成功。 |
   | 4 | 退款失败 | 开发者同意退款，且华为操作退款失败。 |
   | 5 | 超期未处理 | 开发者未按规定时间处理退款订单时，退款订单由华为运营进行审核。 |

## 用户申请退款

**说明** 

* 生态应用订单退款最低系统版本要求为6.16.10（检查版本可参考以下路径“系统设置-华为账号-付款与账单-更多设置-关于”）。
* 退款申请后到退款完成非实时，一般从发起申请退款到完成需要7个工作日左右。

若用户购买应用内数字商品后需要申请退款，可选择某笔订单后根据页面指引，提交退款信息。开发者审核完成后，用户可收到退款金额。

用户可按照以下步骤申请订单退款：

1. 在“手机设置 > 华为账号 > 付款与账单 > 购买记录”中点击待退款的订单，跳转至详情页面，点击“对订单有疑问”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/md1NzlYAQLaulg0R3ccVJA/zh-cn_image_0000002812586066.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB6709A17CDC198442E1EC213A96A77FE9BEA6391A747269D72FD2AEF5AB6A2A)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/JvDEKVrqTM69uYuQjFJDgg/zh-cn_image_0000002812746070.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4063B9BD24F462BB195B7BE75E3C84FF0E626E5F85C4B97203C432E1B578DB1)
2. 在“对订单有疑问”页面，点击“申请退款”，选择退款原因后，提交退款申请，提交后等待应用审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/cXn9x72jTIaGIQT7swMg8w/zh-cn_image_0000002840745913.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=17B14F45674288F615FCAED3C2F6AEFDE04DA984FE94FAE11F185F77205A35DD)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/3lVQBFkuTHyk7SZDIUQPzw/zh-cn_image_0000002840625923.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B0859A657AC3F3E2220F136E76EEC3416C46B3E296125FA9FDD110842CF19A1)

   用户提交退款后，可点击“查看退款记录”，在“退款记录”查看所有退款订单的退款状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/fhjrTAfiQkq6fm2of84xhA/zh-cn_image_0000002812586068.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEF21B26DC6EA6A5C8DF1A76ECCD456664725C7BA79333B950871366EC9C4BD3)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/L1VjBVBUSlerjThtfRwk-w/zh-cn_image_0000002812746072.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=44BEAF91577EAAB50BE38EA087AF53639736D823E1AD95BA1420E65A1F776AE2)

## 应用内接入退款入口

**说明** 

* 仅支持非游戏类应用接入。
* 该退款入口仅支持应用本身所产生的订单的退款。

**拉起退款**

用户发起退款后，应用客户端向IAP Kit发送[createRefundRequest](../harmonyos-references/iap-iap.md#iapcreaterefundrequest)请求拉起退款页面，请求中需携带待退款的订单号（purchaseOrderId）。

**代码示例**

```typescript
import { iap } from '@kit.IAPKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import Logger from '../common/Logger';
// ...
  /**
   * 拉起退款界面
   */
  async createRefundRequest() {
    if (!this.purchaseOrderId) {
      Logger.error(TAG, `Failed to create refund request. Error params`);
      return;
    }
    const context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
    await iap.createRefundRequest(context, this.purchaseOrderId).then(() => {
      // 退款成功
      Logger.info(TAG, 'Succeeded in create refund request.');
      // ...
    }).catch((err: BusinessError) => {
      // 退款失败
      Logger.error(TAG, `Failed to create refund request. Code is ${err.code}, message is ${err.message}`);
      // ...
    });
  }
```
