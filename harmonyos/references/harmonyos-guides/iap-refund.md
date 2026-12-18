---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-refund
title: 退款
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 售后 > 退款
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:40+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:484e3cb4f62c8dd196b0ddbf9c193dd80a4d39cd0a8c7c834db6bda27973b4f6
---

当[用户申请退款](iap-refund.md#用户申请退款)时，对于非游戏类应用，开发者可以在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)上审核退款订单，实现用户的退款。

**说明** 

* 退款只能由用户发起，具体参见[用户申请退款](iap-refund.md#用户申请退款)。
* 对于游戏类应用，[用户申请退款](iap-refund.md#用户申请退款)后，由华为游戏运营人员审核退款，开发者可跳过此章节。

## 开发者审核退款订单

开发者使用退款管理功能，需要拥有至少一个具备退款权限的角色：账号持有者、管理员、App管理员、财务。具体可查看[添加成员账号](../app/team-account-guide-0000002735960448.md#section1674403322314)。

添加完账号后，开发者可按照以下步骤审核用户的退款订单：

1. 开发者登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，点击“应用管理”，在左上角应用卡片处选择待处理退款订单的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/kfMuY1coT3-MsJX4Oycujw/zh-cn_image_0000002838484845.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FD3C4B9918D0E7B8819A9176547926267EC5846F673DF81D48B2F795155C812)
2. 在“推广运营”页签下，点击“产品运营 > 退款管理”，查看用户提交的退款申请，处理退款订单。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/8HK8t8zuSsa6vOlxZGlKOw/zh-cn_image_0000002810364918.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=B712AD023A3A31CE0235C1396490AD62A24478EB1D1F768D0DEA1F7340DE5BAE)
3. 审核或查询退款订单。

   **同意退款**：如果开发者同意退款，可在“退款金额”下输入可退款金额，点击“同意”。在弹窗中点击“确认”，即可完成退款。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/nRG9M4l2RmOJSKsRNTuRCQ/zh-cn_image_0000002838524817.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC5DDC604190D27C237A738FFFDA82C593500C322009610BE7BED7EF06D6B772)

   **驳回退款**：开发者不同意退款，可点击“驳回”，输入驳回原因，点击“确认”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/OmpDKUvHSeOkJlcMBgoSZA/zh-cn_image_0000002810524914.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=C47A7F51D1418B97C13F76E77EA5E2F60803C4B27E896E83B099F280C8C9199F)

   **退款详情页面审核退款**：开发者也可以在退款详情页面审核退款，输入退款金额后选择“同意”或“驳回”，点击提交，完成审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/z2WZdtYHRkKvrt-js4fvgw/zh-cn_image_0000002838484847.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=9072C581089944E90B2CFE7678621E7C0D5D4C35D8B3FF01027C368D616D2697)

   **查询退款订单**：点击“已完成”页签，开发者可以按退款单的“申请时间”由新到旧或者由旧到新的排序，展示已处理的退款单。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/M_HWjJ6USO-JzXapVZ6jUw/zh-cn_image_0000002810364920.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=056A8CC6F3714D99B2E87413763D575ADA19E5C75DFDE5C18F8A5F6DB84A578F)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/M-bVS7eXT8Kj6jKp1c6K4A/zh-cn_image_0000002838524819.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=835484EFCBEBE25F9A59EB82A285B42B1AB32B146F2B155B17A5D39AC92DF12C)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/ke21QM6wQi-uLmEIC-lFxg/zh-cn_image_0000002810524916.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=34E78C3A5288CF1317819668962FCFB77A7832EB888F3B6C0FF270C9FC3D9CDE)
2. 在“对订单有疑问”页面，点击“申请退款”，选择退款原因后，提交退款申请，提交后等待应用审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/5tiHlVeqTSWtf_UumYTCTg/zh-cn_image_0000002838484849.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B9E04885483D517F349BF788F8A0C341096C58BCB3BD19D95A3174BA1031E3E)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/4EUONb3tTmessHjksPaUeg/zh-cn_image_0000002810364922.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=0473A940BD6A38E2BBE767FC404D15907317785449E7EF07F70620FEC72E27CD)

   用户提交退款后，可点击“查看退款记录”，在“退款记录”查看所有退款订单的退款状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/XCHWk7WyT6S2DS4FECMhJw/zh-cn_image_0000002838524821.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2D8ED0679B947BDDC5E2274F505446063512AAE7675C1EADED15B72E27250D0)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/uTz-SnJLQM-QDRU5C3ULuw/zh-cn_image_0000002810524918.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=F18F16EA2DD4C04A1FFEF49FCD94AC3782B8792C8316D9175189C5C62184711F)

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
