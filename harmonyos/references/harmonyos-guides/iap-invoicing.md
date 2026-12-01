---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-invoicing
title: 开票
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 售后 > 开票
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:38+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:00fa08168fad7605c0dbf3baf6754a1fde0d6743af41b21e3570caeed08dcc6b
---

## 用户申请开发票

从6.1.0(23)版本开始，支持开发票功能。若用户购买应用内数字商品后需要申请开发票，可选择需要申请开票的订单后根据页面指引，提交开发票信息。

用户可按照以下步骤：

1. 选择“手机设置 > 华为账号 > 付款与账单 > 发票中心”，点击“开发票”，在需要开发票的订单后，点击“下一步”，进入“开发票”页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/zagaWUguQ6yWVa-Kf7yaGQ/zh-cn_image_0000002797992766.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=44CF672F4ADCEEC92696DE1AFE8C1FB0781258C5703DC360B5F94497EC51A907)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/MxTxFcKtQnOSJqId7HOUYA/zh-cn_image_0000002826632633.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B06DFE40A3EAC09A2E23D6FA184AF3B05E4A99E8E3EFE9349D50A947B6EA5CF)
2. 在“开发票”页面，选择发票类型、抬头类型，输入发票抬头、税号和电子邮箱，然后提交开发票申请，提交后等待即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/wtgHEwbRRfGoVu1GdDzQpw/zh-cn_image_0000002826512691.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=38D1998C9883B9C0739D718B8A00C96B20A3B0A15CD31A42706C5BE66DBD9067)

   用户提交开发票申请后，返回“发票中心”页面，在“我的发票”中查看所有订单的开发票状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/lBxrO7YdRAORtEtwey9uOg/zh-cn_image_0000002798152696.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BED0BE7A3F8C9D7FC51296B7AF2CF85238C98605BE5A72FCE9F527A20BF671F)

## 应用内接入开发票入口

**拉起开发票页面**

用户发起申请开发票后，应用客户端向IAP Kit发送[showManagedInvoices](../harmonyos-references/iap-iap.md#iapshowmanagedinvoices)请求拉起开发票页面，请求中需携带待开发票的订单号（purchaseOrderId）。

**代码示例**

```typescript
import { iap } from '@kit.IAPKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import Logger from '../common/Logger';
// ...
  /**
   * 拉起开发票界面
   */
  async showManagedInvoices() {
    if (!this.purchaseOrderId) {
      Logger.error(TAG, `Failed to show invoice page. Error params`);
      return;
    }
    const context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
    await iap.showManagedInvoices(context, this.purchaseOrderId).then(() => {
      // 请求成功
      Logger.info(TAG, 'Succeeded in showing invoice page.');
      // ...
    }).catch((err: BusinessError) => {
      // 请求失败
      Logger.error(TAG, `Failed to show invoice page. Code is ${err.code}, message is ${err.message}`);
      // ...
    });
  }
```
