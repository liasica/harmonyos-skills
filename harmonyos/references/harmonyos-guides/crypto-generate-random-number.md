---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/crypto-generate-random-number
title: 安全随机数生成(ArkTS)
breadcrumb: 指南 > 系统 > 安全 > Crypto Architecture Kit（加解密算法框架服务） > 随机数 > 安全随机数生成(ArkTS)
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:52+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:0b56af871e1e8233abbb1b0a7ba8c51542ff3fc35af4eb42bac5a6a60f3dd485
---

**说明** 

从API版本12开始，轻量级智能穿戴设备支持获取随机数相关操作。

随机数主要用于临时会话密钥生成和非对称加密算法密钥生成等场景。在加解密场景中，安全随机数生成器需要具备随机性、不可预测性与不可重现性。当前系统生成的随机数满足密码学安全伪随机性要求。

开发者可以调用接口，完成以下功能：

* 生成指定长度的安全随机数，并将其用于生成对应的密钥。
* 指定随机种子，生成一系列的随机序列。

在开发前，开发者应该先对加解密基础知识有一定了解，并熟知以下随机数相关的基本概念：

* **内部状态**

  代表随机数生成器内存中的数值，当内部状态相同时，随机数生成器会生成固定的随机数序列。
* **随机种子**

  一个用来对伪随机数的内部状态进行初始化的数据，随机数生成器通过种子来生成一系列的随机序列。

  当前OpenSSL实现方式，随机数生成器内部状态是不断变化的，即使设置相同的种子，生成的随机数序列也不会相同。

## 支持的算法与规格

随机数生成算法使用OpenSSL的RAND\_priv\_bytes接口生成安全随机数。

| 算法 | 长度（Byte） |
| --- | --- |
| CTR\_DRBG | [1, INT\_MAX] |

## 开发步骤

1. 调用[cryptoFramework.createRandom()](../harmonyos-references/js-apis-cryptoframework.md#cryptoframeworkcreaterandom)，生成随机数实例。
2. （可选）设置DataBlob数据，调用[Random.setSeed()](../harmonyos-references/js-apis-cryptoframework.md#setseed)，为随机数生成池设置种子。
3. 设置指定字节长度，调用[Random.generateRandom()](../harmonyos-references/js-apis-cryptoframework.md#generaterandom)或[Random.generateRandomSync()](../harmonyos-references/js-apis-cryptoframework.md#generaterandomsync10)，生成安全随机数。

   指定字节长度范围为1~INT\_MAX。

* 通过await返回异步结果：

  ```typescript
  import { cryptoFramework } from '@kit.CryptoArchitectureKit';
  import { BusinessError } from '@kit.BasicServicesKit';

  async function doRand() {
    try {
      let rand = cryptoFramework.createRandom();
      let seed = new Uint8Array([1, 2, 3]);
      rand.setSeed({ data: seed });
      let len = 12;
      let randOutput = await rand.generateRandom(len);
      console.info('rand output: ' + randOutput.data);
    } catch (err) {
      let e: BusinessError = err as BusinessError;
      console.error(`call failed: errCode: ${e.code}, errMsg: ${e.message}`);
      // ...
    }
  }
  ```
* 同步返回结果：

  ```typescript
  import { cryptoFramework } from '@kit.CryptoArchitectureKit';
  import { BusinessError } from '@kit.BasicServicesKit';

  function doRandBySync() {
    let rand = cryptoFramework.createRandom();
    let len = 24; // 生成一个24字节的随机数。
    try {
      let randData = rand.generateRandomSync(len);
      if (randData.data.length !== 0) {
        console.info('[Sync]: rand result: ' + randData.data);
      } else {
        console.error('[Sync]: get rand result: fail!');
        // ...
      }
    } catch (error) {
      let e: BusinessError = error as BusinessError;
      console.error(`do rand failed: errCode: ${e.code}, message: ${e.message}`);
      // ...
    }
  }
  ```
