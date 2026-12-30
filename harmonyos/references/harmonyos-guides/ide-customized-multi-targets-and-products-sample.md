---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-customized-multi-targets-and-products-sample
title: 实践说明
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 构建应用 > 配置构建流程 > 配置多目标产物 > 实践说明
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:40+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:3c7660a2fbc755f68109e671cea6fcac06a91f04f123db2b2bddb53f1f647156
---

某对外发布应用共有两个版本：

1. Community社区版本，免费，向个人开发者用户提供绝大部分基础功能，但是不提供部分定制化限定功能及技术支持。

2. Ultimate终极版本，收费，向个人、政企等开发者用户提供全部基础功能，同时提供定制化限定功能及技术支持。

可以看出在Community版本与Ultimate版本之间，部分功能存在重合，同时也存在某些特定功能，因此期望通过一次开发实现差异化，根据不同配置完成多种特定运行环境的开发、预览、打包、调试等功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/IOPnHHcCSMqE8QLJ7zUDCA/zh-cn_image_0000002821743149.png?HW-CC-KV=V1&HW-CC-Date=20261230T011640Z&HW-CC-Expire=31536000000&HW-CC-Sign=287687BE4D5CE507E5663FE716E04D979148DB295905C092D79CB2E502FC5F49)

1. 两个不同版本的软件，可能存在差异：如不同的应用标题、应用图标、版本声明。我们可以在工程级build-profile.json5->app{}->products[]中，可以对两种不同的外发版本进行差异化定制，新增两个product：Community和Ultimate。根据已支持的字段进行定制修改。

   ```json5
   {
     "name": "Ultimate",
     // Ultimate版本签名
     "signingConfig": "Ultimate",
     // Ultimate版本包名
     "bundleName": "com.example.ultimate.app",
     // Ultimate版本应用图标
     "icon": "$media:app_icon",
     // Ultimate版本应用标签
     "label": "$string:app_name",
     "versionCode": 10000,
     "versionName": "1.0.0",
     // Ultimate版本指定资源目录
     "resource": {
       "directories": [
         "./AppScope/ultimateRes"
       ]
     },
     // Ultimate版本指定输出产物名
     "output": {
       "artifactName": "ultimate_version"
     },
     "bundleType": "app",
     "compatibleSdkVersion": "26.0.1",
     "runtimeOS": "HarmonyOS"
   },
   {
     "name": "Community",
     "signingConfig": "Community",
     // Community版本签名
     "bundleName": "com.example.community.app",
     // Community版本包名
     "icon": "$media:app_icon",
     // Community版本应用图标
     "label": "$string:app_name",
     // Community版本应用标签
     "versionCode": 10000,
     "versionName": "1.0.0",
     // Community版本指定资源目录
     "resource": {
       "directories": [
         "./AppScope/communityRes"
       ]
     },
     // Community版本指定输出产物名
     "output": {
       "artifactName": "community_version"
     },
     "bundleType": "app",
     "compatibleSdkVersion": "26.0.1",
     "runtimeOS": "HarmonyOS",
   }
   ```
2. 应用软件部分功能可能针对特定场景存在定制场景：如Ultimate版本的功能A在phone设备类型上免费，在TV设备类型上需要收费；再如Community版本的功能B在2in1设备类型上的启动页与在wearable设备类型上呈现效果存在差异。在模块级build-profile.json5->targets[]中新增2个target：vip和free。

   ```json5
   {
     "name": "vip",
     // 定制vip包输出产物名
     "output": {
       "artifactName": "vipVersion"
     },
     // 定制vip包源码指定页面
     "source": {
       "pages": [
         "pages/vipIndex"
       ]
     },
     // 指定vip包资源目录
     "resource": {
       "directories": [
         "./src/main/ultimateRes"
       ]
     },
     "config": {
       // 指定vip包适用设备类型
       "deviceType": [
         "phone",
         "tablet",
         "2in1"
       ]
     }
   },
   {
     "name": "free",
     // 定制free包输出产物名
     "output": {
       "artifactName": "freeVersion"
     },
     // 定制free包源码指定页面
     "source": {
       "pages": [
         "pages/freeIndex"
       ]
     },
     // 指定free包资源目录
     "resource": {
       "directories": [
         "./src/main/communityRes"
       ]
     },
     "config": {
       // 指定free包适用设备类型
       "deviceType": [
         "phone",
         "tablet"
       ]
     }
   }
   ```
3. 新增product、target后，需要在工程级build-profile.json5->modules[]->targets[]->applyToProducts中，指定关联关系。此处表示当前模块的target具体应用到工程product的配置。

   ```json5
   "targets": [
     {
       "name": "default",
       "applyToProducts": [
         "default",
         "Community",
         "Ultimate"
       ]
     },
     {
       "name": "free",
       "applyToProducts": [
         "default",
         "Community"
       ]
     },
     {
       "name": "vip",
       "applyToProducts": [
         "default",
         "Ultimate"
       ]
     }
   ]
   ```

   由上配置：

   * target：default被应用至product：default、Ultimate、Community中；
   * target：vip被应用至product：default、Ultimate中；
   * target：free被应用至product：default、Community中。
4. 在实际构建中，可通过可视化窗口灵活选择product-target的关联关系以构建出需要的APP/HAP包。

   例：用户需要构建Ultimate版本的且具有vip特性的应用，可以选择product：Ultimate，target：vip，点击**Apply**执行构建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/6VSJ2y9uRFOCsmj0Peiwgg/zh-cn_image_0000002793023206.png?HW-CC-KV=V1&HW-CC-Date=20261230T011640Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCBC18AA37670FAE40FDA8AF2DECEC2827A68572C30AE697A372B5E7FB3D71A6)

   查看构建产物：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/hUO5aE0gQPueFbM9arf8_g/zh-cn_image_0000002792863240.png?HW-CC-KV=V1&HW-CC-Date=20261230T011640Z&HW-CC-Expire=31536000000&HW-CC-Sign=0390E0543C551C396DD638F26D33C15B3A95A4C81781AFCCF40FF092B1AF92B9)
