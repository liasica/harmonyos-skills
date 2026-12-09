---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/crypto-generate-message-digest-sha3
title: 消息摘要计算SHA3(ArkTS)
breadcrumb: 指南 > 系统 > 安全 > Crypto Architecture Kit（加解密算法框架服务） > 消息摘要计算 > 消息摘要计算SHA3(ArkTS)
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:52+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:5b3a6ec8d3f2a19877da884213bb3d7752362a8a8cd92229aa8cf103f8cdec52
---

从API版本22开始，算法库支持使用该算法进行摘要计算操作。

对应的算法规格请查看[消息摘要计算算法规格](crypto-generate-message-digest-overview.md#支持的算法与规格)。

## 开发步骤

在调用update接口传入数据时，可以[一次性传入所有数据](crypto-generate-message-digest-sha3.md#摘要算法一次性传入)，也可以把数据人工分段，然后[分段update](crypto-generate-message-digest-sha3.md#分段摘要算法)。对于同一段数据而言，计算结果没有差异。对于数据量较大的数据，开发者可以根据实际需求选择是否分段传入。

下面分别提供两种方式的示例代码。

### 摘要算法（一次性传入）

1. 调用[cryptoFramework.createMd()](../harmonyos-references/js-apis-cryptoframework.md#cryptoframeworkcreatemd)，指定摘要算法SHA3-256，生成摘要实例（Md）。
2. 调用[Md.update()](../harmonyos-references/js-apis-cryptoframework.md#update-6)，传入自定义消息，进行摘要更新计算。单次update长度没有限制。
3. 调用[Md.digest()](../harmonyos-references/js-apis-cryptoframework.md#digest)，获取摘要计算结果。
4. 调用[Md.getMdLength()](../harmonyos-references/js-apis-cryptoframework.md#getmdlength)，获取摘要计算长度，单位为字节。

* 以使用await方式单次传入数据，获取摘要计算结果为例：

  ```typescript
  import { cryptoFramework } from '@kit.CryptoArchitectureKit';
  import { BusinessError } from '@kit.BasicServicesKit';
  import { buffer } from '@kit.ArkTS';

  async function doMd() {
    try {
      let mdAlgName = 'SHA3-256'; // 摘要算法名。
      let message = 'mdTestMessage'; // 待摘要的数据。
      let md = cryptoFramework.createMd(mdAlgName);
      // 数据量较少时，可以只做一次update，将数据全部传入，接口未对入参长度做限制。
      await md.update({ data: new Uint8Array(buffer.from(message, 'utf-8').buffer) });
      let mdResult = await md.digest();
      console.info('Md result: ' + mdResult.data);
      let mdLen = md.getMdLength();
      console.info('md len: ' + mdLen);
    } catch (err) {
      let e: BusinessError = err as BusinessError;
      console.error(`call failed: errCode: ${e.code}, errMsg: ${e.message}`);
      // ...
    }
  }
  ```
* 以使用同步方式单次传入数据，获取摘要计算结果为例：

  ```typescript
  import { cryptoFramework } from '@kit.CryptoArchitectureKit';
  import { BusinessError } from '@kit.BasicServicesKit';
  import { buffer } from '@kit.ArkTS';

  function doMdBySync() {
    try {
      let mdAlgName = 'SHA3-256'; // 摘要算法名。
      let message = 'mdTestMessage'; // 待摘要的数据。
      let md = cryptoFramework.createMd(mdAlgName);
      // 数据量较少时，可以只做一次update，将数据全部传入，接口未对入参长度做限制。
      md.updateSync({ data: new Uint8Array(buffer.from(message, 'utf-8').buffer) });
      let mdResult = md.digestSync();
      console.info('[Sync]:Md result: ' + mdResult.data);
      let mdLen = md.getMdLength();
      console.info('md len: ' + mdLen);
    } catch (err) {
      let e: BusinessError = err as BusinessError;
      console.error(`call failed: errCode: ${e.code}, errMsg: ${e.message}`);
      // ...
    }
  }
  ```

### 分段摘要算法

1. 调用[cryptoFramework.createMd()](../harmonyos-references/js-apis-cryptoframework.md#cryptoframeworkcreatemd)，指定摘要算法SHA3-256，生成摘要实例（Md）。
2. 传入自定义消息，将一次传入数据量设置为20字节，多次调用[Md.update()](../harmonyos-references/js-apis-cryptoframework.md#update-7)，进行摘要更新计算。
3. 调用[Md.digest()](../harmonyos-references/js-apis-cryptoframework.md#digest-1)，获取摘要计算结果。
4. 调用[Md.getMdLength()](../harmonyos-references/js-apis-cryptoframework.md#getmdlength)，获取摘要计算长度，单位为字节。

* 以使用await方式分段传入数据，获取摘要计算结果为例：

  ```typescript
  import { cryptoFramework } from '@kit.CryptoArchitectureKit';
  import { BusinessError } from '@kit.BasicServicesKit';
  import { buffer } from '@kit.ArkTS';

  async function doLoopMd() {
    try {
      let mdAlgName = 'SHA3-256'; // 摘要算法名。
      let md = cryptoFramework.createMd(mdAlgName);
      // 假设信息总共43字节，根据utf-8编码后，也是43字节。
      let messageText = 'aaaaa.....bbbbb.....ccccc.....ddddd.....eee';
      let messageData = new Uint8Array(buffer.from(messageText, 'utf-8').buffer);
      let updateLength = 20; // 假设以20字节为单位进行分段update，实际并无要求。
      for (let i = 0; i < messageData.length; i += updateLength) {
        let updateMessage = messageData.subarray(i, i + updateLength);
        let updateMessageBlob: cryptoFramework.DataBlob = { data: updateMessage };
        await md.update(updateMessageBlob);
      }
      let mdOutput = await md.digest();
      console.info('md result: ' + mdOutput.data);
      let mdLen = md.getMdLength();
      console.info('md len: ' + mdLen);
    } catch (err) {
      let e: BusinessError = err as BusinessError;
      console.error(`call failed: errCode: ${e.code}, errMsg: ${e.message}`);
      // ...
    }
  }
  ```
* 以使用同步方式分段传入数据，获取摘要计算结果为例：

  ```typescript
  import { cryptoFramework } from '@kit.CryptoArchitectureKit';
  import { BusinessError } from '@kit.BasicServicesKit';
  import { buffer } from '@kit.ArkTS';

  function doLoopMdBySync() {
    try {
      let mdAlgName = 'SHA3-256'; // 摘要算法名。
      let md = cryptoFramework.createMd(mdAlgName);
      // 假设信息总共43字节，根据utf-8编码后，也是43字节。
      let messageText = 'aaaaa.....bbbbb.....ccccc.....ddddd.....eee';
      let messageData = new Uint8Array(buffer.from(messageText, 'utf-8').buffer);
      let updateLength = 20; // 假设以20字节为单位进行分段update，实际并无要求。
      for (let i = 0; i < messageData.length; i += updateLength) {
        let updateMessage = messageData.subarray(i, i + updateLength);
        let updateMessageBlob: cryptoFramework.DataBlob = { data: updateMessage };
        md.updateSync(updateMessageBlob);
      }
      let mdOutput = md.digestSync();
      console.info('[Sync]:md result: ' + mdOutput.data);
      let mdLen = md.getMdLength();
      console.info('md len: ' + mdLen);
    } catch (err) {
      let e: BusinessError = err as BusinessError;
      console.error(`call failed: errCode: ${e.code}, errMsg: ${e.message}`);
      // ...
    }
  }
  ```
