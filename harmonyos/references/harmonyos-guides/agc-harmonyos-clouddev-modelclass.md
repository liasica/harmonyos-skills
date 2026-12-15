---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-modelclass
title: (可选）一键生成Model Class
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云数据库 > (可选）一键生成Model Class
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:37+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:c8eb4294fb935050768e56fbcf346fbc09472db7c8b32ddc4bfa93d522813d82
---

云数据库支持从端侧或者云侧云函数（含云对象）访问云数据库，代码涉及调用云数据库时，需引入对应云数据库对象类型的Model Class。当前支持为对象类型一键生成Server Model与Client Model，供您在端侧及云侧云函数（含云对象）开发时引用。

## 生成Server Model

1. 右击需要调用的对象类型文件（以“Post.json”为例），选择“Generate Server Model”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/3s8A-IeWQBag_gOLevhibA/zh-cn_image_0000002214704509.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=48CFBB4AFAA6DDE04FB843803F9C9A57BCD36D2BC959A37AD7A4E7723AC54BDA)
2. 选择生成的Server Model文件存放的云函数（或云对象）目录，以“id-generator”为例。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/Bm3Ih4hVRVis7WHFN6eLJg/zh-cn_image_0000002214704513.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=10CAE4163156B16D7BE789754CA8BE5023F5344FA1104FEC55FB803901995B93)
3. 点击“OK”。

   指定目录下生成对应对象类型的Server Model文件，后续您便可以在代码中方便地引用该Server Model 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/DjGTHsyCTEGp6j2ecQWfAw/zh-cn_image_0000002179498268.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDDC701775627361D5CD7F876AA5694ED47B7CD0A10250FB38A5D58D81F464B5)
4. 在云对象“id-generator”目录的package.json文件中引入@hw-agconnect/cloud-server依赖。

   ```typescript
   "dependencies": {
     "@hw-agconnect/cloud-server": "latest"
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/OaMTC94lSf2nqGSR4NWeYQ/zh-cn_image_0000002308906729.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D14060016F83107327068D0C0EB84066A84624E92C0409590C50F8AE24720FD)
5. 在云对象文件idGenerator.ts中添加如下代码，实现云函数访问云数据库。

   ```screen
   import { cloud } from '@hw-agconnect/cloud-server'; 
   import { Post } from './Post'; // Post是Server Model 

   // Demo是Post对象类型使用的存储区名
   const collection = cloud.database({ zoneName: 'Demo' }).collection(Post);

   // IdGenerator云对象，实现了对Post对象类型的查询和更新
   export class IdGenerator {
     query() {
       return collection.query().get();
     }

     upsert(posts: Post[]) {
       return new Promise((resolve, reject) => {
         collection.upsert(posts.map(post => Post.parseFrom(post)))
           .then(result => resolve({ result }))
           .catch(err => reject(err))
       });
     }
   }
   ```

   **注意** 

   如果定义的云数据库表字段中包含ByteArray或Date类型的字段，在插入或者更新云数据库时需要使用Server Model的parseFrom方法将入参转化成API识别的类型，例如上述示例中的Post.parseFrom方法。

## 生成Client Model

1. 右击需要调用的对象类型文件（以“Post.json”为例），选择“Generate Client Model”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/OgJKawU9SK2yA2ECQ1-8Gg/zh-cn_image_0000002214858901.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBE34756DF105F52AF07785E551B994341C8CB99F42CE64F0C757AAE3DC4481A)
2. 选择生成的Client Model文件存放的端侧目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/zvCVY8eiRteXIR8Y903_ow/zh-cn_image_0000002214858897.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=E731E5A28C30ECE87E9D7FDFCC8B0E33621789AC3B914897C58DEBE04EC67728)
3. 点击“OK”。

   指定目录下生成对应对象类型的Client Model文件，后续您便可以在端侧代码中方便地引用该Client Model，具体可参考端云一体化工程初始化代码中的Client Model示例（“ets/pages/CloudDb/Post.ts”）在CloudDb.ets以及DbInset.ets中的引用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/Yw-AxTgnRaCIIHGTii_pwg/zh-cn_image_0000002179338564.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D740FD1A79334F6D1AF707FC0DFB876C8924116D4BE6D43E367416F04B2E8FE)
