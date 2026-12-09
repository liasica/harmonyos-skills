---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-refund
title: 退款
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 售后 > 退款
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:44+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:4d0738a1484277d641a7f6aa7f8e9a885606b0742dab7ac720ad51b347d9e874
---

当[用户申请退款](iap-refund.md#用户申请退款)时，对于非游戏类应用，开发者可以在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)上审核退款订单，实现用户的退款。

**说明** 

* 退款只能由用户发起，具体参见[用户申请退款](iap-refund.md#用户申请退款)。
* 对于游戏类应用，[用户申请退款](iap-refund.md#用户申请退款)后，由华为游戏运营人员审核退款，开发者可跳过此章节。

## 开发者审核退款订单

开发者使用退款管理功能，需要拥有至少一个具备退款权限的角色：账号持有者、管理员、App管理员、财务。具体可查看[添加成员账号](../app/team-account-guide-0000002735960448.md#section1674403322314)。

添加完账号后，开发者可按照以下步骤审核用户的退款订单：

1. 开发者登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，点击“应用管理”，在左上角应用卡片处选择待处理退款订单的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/PGHsNHWpQCiqqFNyGnlFNQ/zh-cn_image_0000002801148178.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6BC0482AF98A1C5F17168DC2E545B8FFE34999C6655F3F29D851FE3BC1669DF)
2. 在“推广运营”页签下，点击“产品运营 > 退款管理”，查看用户提交的退款申请，处理退款订单。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/DqMrw6MgSmedPzledH6xCg/zh-cn_image_0000002829708031.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD4AA98E562083CA56AD71E4BD3FFEE86FD8AA9EFD7E3D6D2C60DF2BD5A2F8E4)
3. 审核或查询退款订单。

   **同意退款**：如果开发者同意退款，可在“退款金额”下输入可退款金额，点击“同意”。在弹窗中点击“确认”，即可完成退款。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/xZM11m-jSHO8kcxglcefjQ/zh-cn_image_0000002829747975.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=4659C53D8BB8C1DB7FDC067E072A2B0FBCB24D3A0C55178073697974A8BADB0C)

   **驳回退款**：开发者不同意退款，可点击“驳回”，输入驳回原因，点击“确认”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/XYcYECLxQU61WLf6VYnL-g/zh-cn_image_0000002801308120.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B1C3050460A032F050CB3718F8B553A0812802AEB942220E022917B5DD204C5)

   **退款详情页面审核退款**：开发者也可以在退款详情页面审核退款，输入退款金额后选择“同意”或“驳回”，点击提交，完成审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/wxwfqxkKTs6L802B6WQGVA/zh-cn_image_0000002801148180.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0AD616D648914C04603659F0B13EB8DBEDCB65818E18D04AEA751EB9FB5F84C)

   **查询退款订单**：点击“已完成”页签，开发者可以按退款单的“申请时间”由新到旧或者由旧到新的排序，展示已处理的退款单。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/JFEpqMlGTym4feFftVKY9g/zh-cn_image_0000002829708033.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=525C3336662DD1CD7D78868384ECD0D6FCD41477200FA91191EE17755C3734CF)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/X9JcHxfVRbGEU88LD1ye8Q/zh-cn_image_0000002829747977.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE17A30E5D30EDD91F7600F213837B3EF81606B554CD9F2718F663CA779DC70E)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/mJqVkNpqQw-J4H10sraFPQ/zh-cn_image_0000002801308122.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A737725A6092F346A35EE713239C2D2C7E324B48E23CCE2D6CD898D72DF6C9E)
2. 在“对订单有疑问”页面，点击“申请退款”，选择退款原因后，提交退款申请，提交后等待应用审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/CnkSamSCQJOgb7QUhIX86Q/zh-cn_image_0000002801148182.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=8906AFE26C39023B04567041E29C52949155926FB3E689285257BE9BE5EB8E22)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/cbXTVUXRS6mwRReo_VOpZw/zh-cn_image_0000002829708035.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=00DEEC7F1B62B58AB4D1CB9CFE52B52983D3D7ACB3CC4F1E5635969A3F320CE1)

   用户提交退款后，可点击“查看退款记录”，在“退款记录”查看所有退款订单的退款状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/jTwTxAZaTLaj5Th9nkMMHg/zh-cn_image_0000002829747979.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDEECC0A00BF1C1FE6004C69771215B123B09BAAF200DE64FE0D10350C1A82AA)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/m_pYSE7aRgeXT2T9uyj4fw/zh-cn_image_0000002801308124.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFECB99B6B33DC7EB978C7F2AC772DFE593D9EC1DDA046F26678EF29B6C761BE)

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
