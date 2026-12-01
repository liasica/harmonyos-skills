---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokecloudobj
title: 在端侧调用云对象
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发端侧工程 > 在端侧调用云侧代码 > 在端侧调用云对象
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:07+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:5d863866a7e80e0bf482da7826d187b5698ba1158b3bf5213bc3ac5103337037
---

云对象开发完成后，您可以为其生成端侧调用接口类，供后续端侧工程调用云对象使用。

## 前提条件

请确保[云对象已正确开发并部署](agc-harmonyos-clouddev-deploycloudobj.md)。

## 操作步骤

1. 右击云对象（以“my-cloud-object”为例），选择“Generate Invoke Interface”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/yGsXkJXnRvCC0Oo055chQA/zh-cn_image_0000002179498324.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=982D15B327587C8F6BC71DEE9A7B89C7ABAD7F922750CC8BFAC488E0BFE0FD90)
2. 在弹出的“Generate Invoke Interface”窗口，可以看到生成的端侧调用接口类将默认存储在“Application/cloud\_objects”模块目录下，点击“OK”确认。您也可以点击“...”按钮自定义存储目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/X-i24domRrSn92i5VkJCRA/zh-cn_image_0000002214704581.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DDED1395B810296F293EF35595D32062A0AC3ABE27657984115E722B2079825)
3. DevEco Studio自动打开指定的端侧调用接口类存储目录，该目录包含“ImportObject.ts”文件和“my-cloud-object”文件夹。
   * “ImportObject.ts”文件：定义了importObject方法，可以通过该方法来实例化一个云对象的代理。
   * “my-cloud-object”文件夹：包含了该云对象在端侧可能用到的所有模型。示例中只有一个“MyCloudObject.ts”文件，如果有其它的模型也将生成在该文件夹下。
   * “MyCloudObject.ts”文件：定义了MyCloudObject class，并且定义了add和subtract两个方法。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/ocNfTZNIQRec-gq7J0pV8Q/zh-cn_image_0000002214704573.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC74C33457C0BF29130D068B8836D61541B7C141C16A92408E0687540230B868)
4. 在代码文件中引入云对象。

   ```screen
   import { MyCloudObject, importObject } from 'cloud_objects';
   ```
5. 调用云对象中的方法。

   ```screen
   let myCloudObject = importObject(MyCloudObject); // 使用importObject实例化MyCloudObject的代理
   myCloudObject.add(1, 2).then(addResult => {
     console.log(`1 + 2 = ${addResult.result}`);
   }); // 忽略异常处理
   myCloudObject.subtract(6, 3).then(subtractResult => {
     console.log(`6 - 3 = ${subtractResult.result}`);
   });
   ```

   由于“Generate Invoke Interface”时已经生成所需要的模型以及importObject方法，因此在编码时可以很方便地使用联想、自动引入等DevEco Studio提供的高阶能力，如下图所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/B9sS3NKpTqqle-CBCvzQ5A/zh-cn_image_0000002179498328.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B6CDDD9D2610CE238639227AA67526C37FD17C365C3243DE70F10E97FEA6660)
