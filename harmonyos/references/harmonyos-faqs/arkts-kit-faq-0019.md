---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkts-kit-faq-0019
title: ArkTS随机数及安全随机串生成常见问题
breadcrumb: FAQ > 应用框架开发 > ArkTS语言 > 方舟编程语言（ArkTS） > 常见问题 > ArkTS随机数及安全随机串生成常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:18+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:3ea9dc0666f5bac6e614dba748007630b56504b05b504172fe911a43a1f7548c
---

**Q：在ArkTs中如何生成随机数（如用作字段唯一标识的uuid等）？**

**A：**针对安全要求不高的场景（如唯一标识的uuid字符串生成）可以借助工具包@ohos.util提供的随机数生成api，调用示例如下：

```ts
import { util } from '@kit.ArkTS'

class ConstantUtils {
  // 调用此函数会生成两个UUID，其中一个UUID进行缓存，一个UUID用于输出
  // 首次调用时，参数是true或false无区别；下次调用时，如果参数是true，依旧缓存上次UUID，并生成新的UUID；如果参数是false，将生成两个UUID，其中一个UUID进行缓存，一个UUID进行输出。
  // 默认true
  uuid1: string = util.generateRandomUUID(false);
  uuid2: string = util.generateRandomUUID(true);

  // 返回Uint8Array类型，参数同generateRandomUUID
  uuid3: Uint8Array = util.generateRandomBinaryUUID(true);
  uuid4: string = JSON.stringify(util.generateRandomBinaryUUID(true));
}
```

**Q：如何生成安全的随机数字串？**

**A：**对于安全要求比较高的场景，推荐使用加解密算法库框架@ohos.security.cryptoFramework包生成安全随机数，操作步骤如下：

1. 通过接口createRandom生成随机数操作实例。
2. 接受输入长度，通过接口generateRandom，生成指定长度的随机数。
3. 接受DataBlob数据，通过接口setSeed，为随机数生成池设置种子。具体代码示例如下：

   ```ts
   import cryptoFramework from '@ohos.security.cryptoFramework';
   import { BusinessError } from '@ohos.base';

   // Generate a random number in promise mode.
   function doRandByPromise() {
     let rand = cryptoFramework.createRandom();
     let len = 4; // Generate a 4-byte random number.
     let promiseGenerateRand = rand.generateRandom(len);
     promiseGenerateRand.then(randData => {
       console.info("[Promise]: rand result: " + randData.data);
       try {
         rand.setSeed(randData);
       } catch (error) {
         let e: BusinessError = error as BusinessError;
         console.error(`setSeed failed, ${e.code}, ${e.message}`);
       }
     }).catch((error: BusinessError) => {
       console.error("[Promise]: error: " + error.message);
     });
   }

   // Generate a random number in callback mode.
   function doRandByCallback() {
     let rand = cryptoFramework.createRandom();
     let len = 4; // Generate a 4-byte random number.
     rand.generateRandom(len, (err, randData) => {
       if (err) {
         console.error("[Callback]: err: " + err.code);
       } else {
         console.info("[Callback]: generate random result: " + randData.data);
         try {
           rand.setSeed(randData);
         } catch (error) {
           let e: BusinessError = error as BusinessError;
           console.error(`setSeed failed, ${e.code}, ${e.message}`);
         }
       }
     });
   }

   // Generate a random number synchronously.
   function doRandBySync() {
     let rand = cryptoFramework.createRandom();
     let len = 24; // Generate a 24-byte random number.
     try {
       let randData = rand.generateRandomSync(len);
       if (randData != null) {
         console.info("[Sync]: rand result: " + randData.data);
       } else {
         console.error("[Sync]: get rand result fail!");
       }
     } catch (error) {
       let e: BusinessError = error as BusinessError;
       console.error(`do rand failed, ${e.code}, ${e.message}`);
     }
   }
   ```

   上面的方法1【doRandBySync】中，【rand.generateRandomSync】用于“同步生成指定长度的随机数”；它的参数是指定生成随机数的长度，单位为字节，范围在1到INT\_MAX之间。

   该方法会同步生成指定长度的随机数，并返回一个DataBlob对象；返回的DataBlob对象中存储了生成的随机数，而DataBlob对象是一个字节数组，可以包含多个字节。当前随机数只能指定长度，无法指定范围，可以将得到的随机数自定义范围；如下所示：

   ```ts
   let rand = cryptoFramework.createRandom();
   // 设置生成随机数的字节长度为1
   let randData = rand.generateRandomSync(1);
   // 自定义范围(0-10之内)
   let num: number = randData.data[0] * 10 / 255;
   console.log("随机数:" + num);
   ```
