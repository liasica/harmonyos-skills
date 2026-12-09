---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-invoicing
title: 开票
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 售后 > 开票
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:44+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:a4f323cc265a2604b8170624c864bbb52e5b47b360769e3f81c7d209a02e5a26
---

## 用户申请开发票

从6.1.0(23)版本开始，支持开发票功能。若用户购买应用内数字商品后需要申请开发票，可选择需要申请开票的订单后根据页面指引，提交开发票信息。

用户可按照以下步骤：

1. 选择“手机设置 > 华为账号 > 付款与账单 > 发票中心”，点击“开发票”，在需要开发票的订单后，点击“下一步”，进入“开发票”页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/piQg5ke0RaiPd2SS7a1Bdw/zh-cn_image_0000002801148184.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=14BA5E3A7F22F28F1F98404F0E067BD802C4D3992DAA66C2FF9D22E46070971A)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/wQ2tCWDrShaj765Z8jJt6w/zh-cn_image_0000002829708037.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=166582435FE21017BCB4EF0389FD09639F95BE462C10B161AD18FFB56D28D61F)
2. 在“开发票”页面，选择发票类型、抬头类型，输入发票抬头、税号和电子邮箱，然后提交开发票申请，提交后等待即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/5TDUViFlReqygoj7asHd_A/zh-cn_image_0000002829747981.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B05648834479F59BCAC7E09C6427902036882DB8D6E600160B9752D6ECEBA13)

   用户提交开发票申请后，返回“发票中心”页面，在“我的发票”中查看所有订单的开发票状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/jB962yltQ5aCaVXXd9WkYQ/zh-cn_image_0000002801308126.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=B81C3FA88EF7F7FDD6C1AACC7B8C1CA8C3EA45A9A8BFCC37073999F5A80BBA09)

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
