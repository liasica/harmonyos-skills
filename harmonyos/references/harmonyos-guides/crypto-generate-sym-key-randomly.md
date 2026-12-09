---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/crypto-generate-sym-key-randomly
title: 随机生成对称密钥(ArkTS)
breadcrumb: 指南 > 系统 > 安全 > Crypto Architecture Kit（加解密算法框架服务） > 密钥生成与转换 > 随机生成对称密钥(ArkTS)
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:50+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:df40d8907de8f3c7340856aebf659d37f2035dcbe43c0c01b59f78f3ba2cd740
---

以AES和SM4为例，随机生成对称密钥（SymKey），并获得二进制数据。

对称密钥对象可用于后续加解密操作，二进制数据可用于存储或传输。

## 随机生成AES密钥

对应的算法规格请查看[对称密钥生成和转换规格：AES](crypto-key-generation-conversion.md#aes)。

1. 调用[cryptoFramework.createSymKeyGenerator()](../harmonyos-references/js-apis-cryptoframework.md#cryptoframeworkcreatesymkeygenerator)，指定字符串参数'AES256'，创建密钥算法为AES、密钥长度为256位的对称密钥生成器（SymKeyGenerator）。
2. 调用[SymKeyGenerator.generateSymKey()](../harmonyos-references/js-apis-cryptoframework.md#generatesymkey-1)，随机生成对称密钥对象（SymKey）。
3. 调用[SymKey.getEncoded()](../harmonyos-references/js-apis-cryptoframework.md#getencoded)，获取密钥对象的二进制数据。

* 以使用Promise方式随机生成AES密钥为例：

  ```typescript
  import { cryptoFramework } from '@kit.CryptoArchitectureKit';
  import { BusinessError } from '@kit.BasicServicesKit';

  async function testGenerateAesKey() {
    try {
      // 创建SymKeyGenerator实例
      let symKeyGenerator = cryptoFramework.createSymKeyGenerator('AES256');
      // 使用密钥生成器随机生成对称密钥
      let key = await symKeyGenerator.generateSymKey();
      // 获取对称密钥的二进制数据，输出256位密钥。长度为32字节
      let encodedKey = key.getEncoded();
      console.info('key hex: ' + encodedKey.data);
    } catch (err) {
      let e: BusinessError = err as BusinessError;
      console.error(`testGenerateAesKey failed: errCode: ${e.code}, message: ${e.message}`);
      // ...
    }
  }
  ```
* 同步方法（调用方法[generateSymKeySync()](../harmonyos-references/js-apis-cryptoframework.md#generatesymkeysync12)）：

  ```typescript
  import { cryptoFramework } from '@kit.CryptoArchitectureKit';
  import { BusinessError } from '@kit.BasicServicesKit';

  function testSyncGenerateAesKey() {
    try {
      // 创建SymKeyGenerator实例
      let symKeyGenerator = cryptoFramework.createSymKeyGenerator('AES256');
      // 使用密钥生成器随机生成对称密钥
      let symKey = symKeyGenerator.generateSymKeySync();
      // 获取对称密钥的二进制数据，输出256位密钥。长度为32字节
      let encodedKey = symKey.getEncoded();
      console.info('key hex: ' + encodedKey.data);
    } catch (err) {
      let e: BusinessError = err as BusinessError;
      console.error(`testSyncGenerateAesKey failed: errCode: ${e.code}, errMsg: ${e.message}`);
      // ...
    }
  }
  ```

## 随机生成SM4密钥

对应的算法规格请查看[对称密钥生成和转换规格：SM4](crypto-key-generation-conversion.md#sm4)。

1. 调用[cryptoFramework.createSymKeyGenerator()](../harmonyos-references/js-apis-cryptoframework.md#cryptoframeworkcreatesymkeygenerator)，指定字符串参数'SM4\_128'，创建密钥算法为SM4、密钥长度为128位的对称密钥生成器（SymKeyGenerator）。

   如果开发者需要使用其他算法，请注意修改此处入参的字符串参数。
2. 调用[SymKeyGenerator.generateSymKey()](../harmonyos-references/js-apis-cryptoframework.md#generatesymkey-1)，随机生成对称密钥对象（SymKey）。
3. 调用[SymKey.getEncoded()](../harmonyos-references/js-apis-cryptoframework.md#getencoded)，获取密钥对象的二进制数据。

* 以使用Promise方式随机生成SM4密钥为例：

  ```typescript
  import { cryptoFramework } from '@kit.CryptoArchitectureKit';
  import { BusinessError } from '@kit.BasicServicesKit';

  async function testGenerateSM4Key() {
    try {
      // 创建SymKeyGenerator实例
      let symKeyGenerator = cryptoFramework.createSymKeyGenerator('SM4_128');
      // 使用密钥生成器随机生成对称密钥
      let key = await symKeyGenerator.generateSymKey();
      // 获取对称密钥的二进制数据，输出128位字节流。长度为16字节
      let encodedKey = key.getEncoded();
      console.info('key hex: ' + encodedKey.data);
    } catch (err) {
      let e: BusinessError = err as BusinessError;
      console.error(`testGenerateSM4Key failed: errCode: ${e.code}, message: ${e.message}`);
      // ...
    }
  }
  ```
* 同步方法（调用方法[generateSymKeySync()](../harmonyos-references/js-apis-cryptoframework.md#generatesymkeysync12)）：

  ```typescript
  import { cryptoFramework } from '@kit.CryptoArchitectureKit';
  import { BusinessError } from '@kit.BasicServicesKit';

  function testSyncGenerateSm4Key() {
    try {
      // 创建SymKeyGenerator实例
      let symKeyGenerator = cryptoFramework.createSymKeyGenerator('SM4_128');
      // 使用密钥生成器随机生成对称密钥
      let symKey = symKeyGenerator.generateSymKeySync();
      // 获取对称密钥的二进制数据，输出128位字节流。长度为16字节
      let encodedKey = symKey.getEncoded();
      console.info('key hex: ' + encodedKey.data);
    } catch (err) {
      let e: BusinessError = err as BusinessError;
      console.error(`testSyncGenerateSm4Key failed: errCode: ${e.code}, errMsg: ${e.message}`);
      // ...
    }
  }
  ```
