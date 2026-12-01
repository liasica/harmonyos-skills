---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-refund
title: 退款
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 售后 > 退款
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:38+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:6208c190b89e812d21cdb2ab6354460c0f0c994eb988987767dd240f1a74c8c0
---

当[用户申请退款](iap-refund.md#用户申请退款)时，对于非游戏类应用，开发者可以在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)上审核退款订单，实现用户的退款。

**说明** 

* 退款只能由用户发起，具体参见[用户申请退款](iap-refund.md#用户申请退款)。
* 对于游戏类应用，[用户申请退款](iap-refund.md#用户申请退款)后，由华为游戏运营人员审核退款，开发者可跳过此章节。

## 开发者审核退款订单

开发者使用退款管理功能，需要拥有至少一个具备退款权限的角色：账号持有者、管理员、App管理员、财务。具体可查看[添加成员账号](../app/team-account-guide-0000002735960448.md#section1674403322314)。

添加完账号后，开发者可按照以下步骤审核用户的退款订单：

1. 开发者登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，点击“应用管理”，在左上角应用卡片处选择待处理退款订单的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/q3TVAXK2QbKlv69yk6OaMQ/zh-cn_image_0000002797992760.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=A168BC612C11E6CE41035B8937549BF87094B418B83E12E5C4F725E0ED2F8351)
2. 在“推广运营”页签下，点击“产品运营 > 退款管理”，查看用户提交的退款申请，处理退款订单。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/XNYWIVlIQSq1j_-hwKPgZA/zh-cn_image_0000002826632627.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=79AEB4E48CBF42B6912E6EBBFA6762F7DB4990A66A02EE0B80A0815FD9827E72)
3. 审核或查询退款订单。

   **同意退款**：如果开发者同意退款，可在“退款金额”下输入可退款金额，点击“同意”。在弹窗中点击“确认”，即可完成退款。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/nziCHFdjS0innPR_GLaNcg/zh-cn_image_0000002826512685.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0226332C551660A2DF490162C4E8DDF79A186DC2EAB67715380B6B1F122A30F)

   **驳回退款**：开发者不同意退款，可点击“驳回”，输入驳回原因，点击“确认”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/KMAJQsYKSCyKWQjlZQxJ-w/zh-cn_image_0000002798152690.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3C5268B30324970F57DD817303FC79A95B79C9C2790118F61307382088C184A)

   **退款详情页面审核退款**：开发者也可以在退款详情页面审核退款，输入退款金额后选择“同意”或“驳回”，点击提交，完成审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/o64dwB3JSWW-YdOi2c1-Hw/zh-cn_image_0000002797992762.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5E250D9EBD36CD8D9828171E5EB0ED82C2E1E3554128C2CA339A6B5A7B22698)

   **查询退款订单**：点击“已完成”页签，开发者可以按退款单的“申请时间”由新到旧或者由旧到新的排序，展示已处理的退款单。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/i0ude57IRQGs9bct_cfdAA/zh-cn_image_0000002826632629.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=932F22DB6BF2B9D28093846E674730C9AD6B1510AEF7FBCAE3F8E8C6B3F932EC)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/oEDn8rj0SuWqt_qAFdeNRQ/zh-cn_image_0000002826512687.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=2006C58AF00788993006B2A02F06103D181B64A25BC6F5634CBCC44BFC8CDA84)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/8GfJvjmnSCiyhlwXSedv3Q/zh-cn_image_0000002798152692.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=506BE128E71DD96E50FAF2DFB08B8556B9FF51E06C567C91AC81C8E6FE46A76B)
2. 在“对订单有疑问”页面，点击“申请退款”，选择退款原因后，提交退款申请，提交后等待应用审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/BU8qxn1fROS0ExtMGubfJg/zh-cn_image_0000002797992764.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAF6998024388BFBB3569E817B0D207E013D8985D93CD80019E11E1B716973BC)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/bTWIqD7kSGi5BXPErKw9rQ/zh-cn_image_0000002826632631.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4B42637CDFC567AC833343246DF30CB0AEDB8033844F38F9AA9AE6CBAD5972C)

   用户提交退款后，可点击“查看退款记录”，在“退款记录”查看所有退款订单的退款状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Ww7-MhK8SS6TPr76_Gdggg/zh-cn_image_0000002826512689.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DBB1EACDAC8AB6E1B37E4B6889478BEC6A7D5CEA62D75EDE63F42F714BDE98C)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/OYhWf3uBS4mdOpocmngGQQ/zh-cn_image_0000002798152694.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7C5EAF050DAF7F5FEE318F53F76A0711E0118AFB5E27CF510F9C2C7DA6D09AB)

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
