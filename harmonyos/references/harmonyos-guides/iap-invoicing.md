---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-invoicing
title: 开票
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 售后 > 开票
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:40+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:4190543ec117a6ee6275898a4f00307c8b0aedd36bd3e513e08d2b78f6157108
---

## 用户申请开发票

从6.1.0(23)版本开始，支持开发票功能。若用户购买应用内数字商品后需要申请开发票，可选择需要申请开票的订单后根据页面指引，提交开发票信息。

用户可按照以下步骤：

1. 选择“手机设置 > 华为账号 > 付款与账单 > 发票中心”，点击“开发票”，在需要开发票的订单后，点击“下一步”，进入“开发票”页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/wMAe2DtqRMCIiXliSK5LHg/zh-cn_image_0000002838484851.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=76C833114D02F416FAD4115BFA7A786DF906F552099BA2586709762F21730651)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/rgfKJBKYQlKo8KrlDXpR0Q/zh-cn_image_0000002810364924.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFE23319FC3F5404D4F28D720AD00E3055DFDB9CE905FF9138967CCB29543CA8)
2. 在“开发票”页面，选择发票类型、抬头类型，输入发票抬头、税号和电子邮箱，然后提交开发票申请，提交后等待即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/w6Mu18vAT5WSfxX55Vf29g/zh-cn_image_0000002838524823.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D6B1779C9B4AC2F821CABFD0920319C233C5179CEA01E647C08B94EFC799788)

   用户提交开发票申请后，返回“发票中心”页面，在“我的发票”中查看所有订单的开发票状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/pgQMbn-DRCOz0gb1IR4dFg/zh-cn_image_0000002810524920.png?HW-CC-KV=V1&HW-CC-Date=20261218T232840Z&HW-CC-Expire=31536000000&HW-CC-Sign=BABC6B15FCFC9EDC86C8664515715005CE5303E77F428751BED4FE1A7E03A58D)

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
