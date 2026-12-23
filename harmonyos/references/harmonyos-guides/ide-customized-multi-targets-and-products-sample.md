---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-customized-multi-targets-and-products-sample
title: 实践说明
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 构建应用 > 配置构建流程 > 配置多目标产物 > 实践说明
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:47+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:338ac4618d36e61376bb8e954816b5d0a348920b13e8b5eebc0a1161bd4a106a
---

某对外发布应用共有两个版本：

1. Community社区版本，免费，向个人开发者用户提供绝大部分基础功能，但是不提供部分定制化限定功能及技术支持。

2. Ultimate终极版本，收费，向个人、政企等开发者用户提供全部基础功能，同时提供定制化限定功能及技术支持。

可以看出在Community版本与Ultimate版本之间，部分功能存在重合，同时也存在某些特定功能，因此期望通过一次开发实现差异化，根据不同配置完成多种特定运行环境的开发、预览、打包、调试等功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/htB2R6znTW2JZsTfSR8FtQ/zh-cn_image_0000002838711547.png?HW-CC-KV=V1&HW-CC-Date=20261223T001546Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3A9B96C45EC0E25143CB3C48458DEA775D9D2E2ACFB7E33D642C062DC9978AC)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/zkoVE8O9QZyBtlfQ4OjnGw/zh-cn_image_0000002810591618.png?HW-CC-KV=V1&HW-CC-Date=20261223T001546Z&HW-CC-Expire=31536000000&HW-CC-Sign=2017E5A9C7D46D55C349DBC0702709034FA7FFF47D000A5C8C41DAF878258510)

   查看构建产物：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/Kaqr7xsuS6SbpzXLkV5nBg/zh-cn_image_0000002810591622.png?HW-CC-KV=V1&HW-CC-Date=20261223T001546Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F49A2C3F6CB0BC5430D78D31D68D0985E00F2BAD49104250F4E474B8F42654C)
