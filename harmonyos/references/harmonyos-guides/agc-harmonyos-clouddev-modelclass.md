---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-modelclass
title: (可选）一键生成Model Class
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云数据库 > (可选）一键生成Model Class
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:09+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:e9a62f009c683c912a37522e94cc43577522ad0a3f34c352e92f256139009cbb
---

云数据库支持从端侧或者云侧云函数（含云对象）访问云数据库，代码涉及调用云数据库时，需引入对应云数据库对象类型的Model Class。当前支持为对象类型一键生成Server Model与Client Model，供您在端侧及云侧云函数（含云对象）开发时引用。

## 生成Server Model

1. 右击需要调用的对象类型文件（以“Post.json”为例），选择“Generate Server Model”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/jrVFnL4WTNaEpxJrNOdQ5w/zh-cn_image_0000002214704509.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=300B851D9FCFCFB8D3EE8957AD6D4EB24CE5BE826A6BBC3E9E2BEBACC4D590D9)
2. 选择生成的Server Model文件存放的云函数（或云对象）目录，以“id-generator”为例。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/aIl1LTW4SL2SCnZUoECXXw/zh-cn_image_0000002214704513.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=5327FF48DC3F6694458922C4392C48C3E98D69257EDD26B7A2FD06FFAA8245C3)
3. 点击“OK”。

   指定目录下生成对应对象类型的Server Model文件，后续您便可以在代码中方便地引用该Server Model 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/NJT5a3xWSAeLEHfUM_Mx3g/zh-cn_image_0000002179498268.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3C0AD4CB9FE02AFA947AA5F92C1C02FC8C8C2B1412001EF67C8D10541BC0278)
4. 在云对象“id-generator”目录的package.json文件中引入@hw-agconnect/cloud-server依赖。

   ```typescript
   "dependencies": {
     "@hw-agconnect/cloud-server": "latest"
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/XoKUdFFiRnOddWGgBU9dmg/zh-cn_image_0000002308906729.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=56B7751ACF69FA3440E399BD8F0B2D61B3A7A9E95A80FDB804FE8D85172635E6)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/3RmhFCQ4Sl2Z6ef98Y3Ltw/zh-cn_image_0000002214858901.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=8420995220F1214E2FFE7E5EFE745A41FCF73CC47B384DEB7D3DDD022937AF22)
2. 选择生成的Client Model文件存放的端侧目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/MtjPFyp-S9Cs6T8D1bCVWA/zh-cn_image_0000002214858897.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=53ACB58E7D67E43B9E178BD232A0074B9C2079DCAE4D02F4D8B82436E5D45A48)
3. 点击“OK”。

   指定目录下生成对应对象类型的Client Model文件，后续您便可以在端侧代码中方便地引用该Client Model，具体可参考端云一体化工程初始化代码中的Client Model示例（“ets/pages/CloudDb/Post.ts”）在CloudDb.ets以及DbInset.ets中的引用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/n9n6AfkqR2amL-W4FgjuOQ/zh-cn_image_0000002179338564.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFA87C6C16B5C31CE5C86412E4A2C095E962BFBF5DA3D2B22238F384580C65A8)
