---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-invoicing
title: 开票
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 售后 > 开票
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:33+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:d33c820979e177c5d7f4e7012e036946cb2c471f4345fbc31942ab375b3e43e9
---

## 用户申请开发票

从6.1.0(23)版本开始，支持开发票功能。若用户购买应用内数字商品后需要申请开发票，可选择需要申请开票的订单后根据页面指引，提交开发票信息。

用户可按照以下步骤：

1. 选择“手机设置 > 华为账号 > 付款与账单 > 发票中心”，点击“开发票”，在需要开发票的订单后，点击“下一步”，进入“开发票”页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/20E8x7zcS-yjdOsVmP2ReA/zh-cn_image_0000002840745915.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=B88AA1C10C0757E368C35AB7392234BDC0BC72AE800A86D2F9B81AF77E148722)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/F4e5BdsORfig-yjJ1JvZJQ/zh-cn_image_0000002840625925.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=07D934E387339B7E9341F7442F6B954F6481FCA051CC4E864DDEA3B370AA6546)
2. 在“开发票”页面，选择发票类型、抬头类型，输入发票抬头、税号和电子邮箱，然后提交开发票申请，提交后等待即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/6_1ZGr4NR6O-kWxwSNi5rA/zh-cn_image_0000002812586070.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F2C886C570806736B7574D4AC3B40C14173D4A51FD5973E17B84A070B710A5A)

   用户提交开发票申请后，返回“发票中心”页面，在“我的发票”中查看所有订单的开发票状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/DBxIQJoKRgO_Cbq6j2cMoQ/zh-cn_image_0000002812746074.png?HW-CC-KV=V1&HW-CC-Date=20261225T000033Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFA6B2D85415CA7CEA36BE77B561156FE63566B3310F68C5303B9809D31FA182)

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
