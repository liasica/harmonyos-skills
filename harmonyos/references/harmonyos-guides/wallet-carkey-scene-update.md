---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-carkey-scene-update
title: 更新车钥匙
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 数字车钥匙 > 开发场景 > 更新车钥匙
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:23+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:cb4b74890a94dc84b1479b762ffe1e3dd40d9c1c12fe0395093b63a0d31237e5
---

当车钥匙信息发生变化时，车主App通知钱包更新实例数据，完成移动端数字车钥匙更新。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/lAJoaSa9THCnYCS8d8JvTw/zh-cn_image_0000002834466417.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=417F7FC6360FC19275471E85BA817DA03EAE9862315A29218014BC15026B8E19)

## 服务端开发

收到车主App或者DK服务器管理台的更新请求之后，由DK服务器调用车钥匙更新到钱包服务器完成[更新车钥匙](../harmonyos-references/wallet-rest-api-carkey.md#车钥匙数据更新)。然后钱包服务器会推送更新请求给钱包App完成移动端的更新。

## 客户端开发（可选）

DK服务器调用钱包服务器接口[更新车钥匙](wallet-carkey-scene-update.md#服务端开发)为异步流程，可能存在延迟。车主App可以调用[updatePass](../harmonyos-references/wallet-walletpass.md#updatepass)接口，立刻触发钱包端云对账，及时更新车钥匙。

```typescript
async updatePass(): Promise<void> {
  const passStr = JSON.stringify({
    passType: this.passType,
  });
  try {
    const result = await this.walletPassClient.updatePass(passStr);
    const updatePassResult = JSON.parse(result) as UpdatePassResult;
    if (updatePassResult.result === '0') {
      console.info('Succeeded in updating pass');
    }
  } catch (err) {
    console.error(`Failed to update pass, code:${err.code} message:${err.message}`);
  }
}
```
