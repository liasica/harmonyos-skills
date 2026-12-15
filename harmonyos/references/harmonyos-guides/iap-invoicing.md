---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-invoicing
title: 开票
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 售后 > 开票
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:12+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:469950fb5c5192f455013d82d9c160362e83b950988cd655443cfe70cc4df619
---

## 用户申请开发票

从6.1.0(23)版本开始，支持开发票功能。若用户购买应用内数字商品后需要申请开发票，可选择需要申请开票的订单后根据页面指引，提交开发票信息。

用户可按照以下步骤：

1. 选择“手机设置 > 华为账号 > 付款与账单 > 发票中心”，点击“开发票”，在需要开发票的订单后，点击“下一步”，进入“开发票”页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/cSvladCkT--y7j0bTFmFPw/zh-cn_image_0000002806146384.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=8654F5F8CF6A88E5A6CA03E396EBC4316C3A155FC466019315CB327E2194E72A)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/_T_l9OafS-i5vfYM1P56EA/zh-cn_image_0000002834386143.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE16F2321433AD8CCDDA8AC6CA18FB92F66D6276E40BAF6A30D7129E3FFC1BA7)
2. 在“开发票”页面，选择发票类型、抬头类型，输入发票抬头、税号和电子邮箱，然后提交开发票申请，提交后等待即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/u26n2mbUR_SZyd9RNiUbOA/zh-cn_image_0000002805986456.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8E84D397D5E4C1B543A7A17FC9943EE1D27A44435C929288D5B9AD164DF5842)

   用户提交开发票申请后，返回“发票中心”页面，在“我的发票”中查看所有订单的开发票状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/6B3lXw9FThOzFNy36-L7zQ/zh-cn_image_0000002834466139.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=B79464C3D9FE9EC99584799B84A73B9F48126310C1525556EB153328E1011E33)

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
