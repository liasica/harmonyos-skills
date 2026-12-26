---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-invoicing
title: 开票
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 售后 > 开票
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:00+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:291ce7830498e5bba9e166515e9616cbedec2334e6419ac359b4cec5dbe7ff29
---

## 用户申请开发票

从6.1.0(23)版本开始，支持开发票功能。若用户购买应用内数字商品后需要申请开发票，可选择需要申请开票的订单后根据页面指引，提交开发票信息。

用户可按照以下步骤：

1. 选择“手机设置 > 华为账号 > 付款与账单 > 发票中心”，点击“开发票”，在需要开发票的订单后，点击“下一步”，进入“开发票”页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/B77ezYvMQjOnYVtCETvAgw/zh-cn_image_0000002815579050.png?HW-CC-KV=V1&HW-CC-Date=20261226T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F15892315B2DE3AA04474B5767A6502C55C66055EF769CCD74B80D205B71AA9)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/N94SYq10RSmAEwM2mJLchA/zh-cn_image_0000002843858793.png?HW-CC-KV=V1&HW-CC-Date=20261226T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=D44521B7CB79C5E7B3B40BB1D5FC82BAF93076CF5960E3078C0C14E4A1A27115)
2. 在“开发票”页面，选择发票类型、抬头类型，输入发票抬头、税号和电子邮箱，然后提交开发票申请，提交后等待即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/lLFq6JnaRzWuk2afVSpLYA/zh-cn_image_0000002843778813.png?HW-CC-KV=V1&HW-CC-Date=20261226T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5C235BC682675417DFB4871D9B1F9FD18EBE0DF80E330E2FCE2964040E00C78)

   用户提交开发票申请后，返回“发票中心”页面，在“我的发票”中查看所有订单的开发票状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/OqxMPI5ZQBWTygC7cRukGA/zh-cn_image_0000002815739022.png?HW-CC-KV=V1&HW-CC-Date=20261226T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4796B1CBA8A5B41D1AE58E510E6CD890EEB1E3124D47C909EE5BE6966DA0233)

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
