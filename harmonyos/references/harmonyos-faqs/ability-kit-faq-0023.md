---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ability-kit-faq-0023
title: 如何判断应用是release包还是debug包
breadcrumb: FAQ > 应用框架开发 > 程序框架 > 程序框架（Ability） > 常见问题 > 如何判断应用是release包还是debug包
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:14+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:c5e7deedc2192964fa60c72d752ff0f6999330a52f5fcdd6da74b7f9e19cb777
---

**Q：如何判断应用是否为release包？ApplicationInfo中的debug属性是否可以用于判断编译模式？**

**A：**方法一：通过命令行：

* bm dump -n [bundleName] |grep appProvisionType：判断应用程序签名证书文件的类型来判断release还是debug。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/xNDePR9zTluT0Mj8e_LDOA/zh-cn_image_0000002827867417.png?HW-CC-KV=V1&HW-CC-Date=20261222T020814Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF1A201668F848AC81D0B128834276291635B16B241EC4F4C402106A4FCE61EF)
* bm dump -n [bundleName] |grep debug：标识应用是否处于调试模式，取值为true表示应用处于调试模式，取值为false表示应用处于非调试模式，以及应用程序签名证书文件的类型。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/KIOrtGcPRWiX1XsdG3io1A/zh-cn_image_0000002827867421.png?HW-CC-KV=V1&HW-CC-Date=20261222T020814Z&HW-CC-Expire=31536000000&HW-CC-Sign=09BF0E1B587987836F41FBF2B271BC689EDC5B0DB6DA6CC244CDDA7A1EE5D408)

方法二：通过bundleManager.getBundleInfoForSelf获取自身的应用程序信息：

* [ApplicationInfo.appProvisionType](../harmonyos-references/js-apis-bundlemanager-applicationinfo.md)表示应用程序签名证书文件的类型，分为debug和release两种类型。示例代码如下：

  ```ts
  import { bundleManager } from '@kit.AbilityKit';
  import { BusinessError } from '@kit.BasicServicesKit';

  @Entry
  @Component
  struct Index {

    build() {
      RelativeContainer() {
        Text('查询应用程序信息')
          .id('HelloWorld')
          .fontSize('25vp')
          .fontWeight(FontWeight.Bold)
          .alignRules({
            center: { anchor: '__container__', align: VerticalAlign.Center },
            middle: { anchor: '__container__', align: HorizontalAlign.Center }
          })
          .onClick(() => {
            let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_APPLICATION;
            bundleManager.getBundleInfoForSelf(bundleFlags).then((data) => {
              let appProvisionType = data.appInfo.appProvisionType;
              console.info(`应用签名证书类型: ${appProvisionType}`);
            }).catch((err: BusinessError) => {
              console.info(`code: ${err.code}; message: ${err.message}`);
            });
          })
      }
      .height('100%')
      .width('100%')
    }
  }
  ```

方法三：在编译构建时，Hvigor会生成BuildProfile类，可以通过该类在运行时获取编译构建参数，BuildProfile.BUILD\_MODE\_NAME即为编译模式。参考链接：[获取自定义编译参数-能力说明](../harmonyos-guides/ide-hvigor-get-build-profile-para-guide.md)。

[ApplicationInfo](../harmonyos-references/js-apis-bundlemanager-applicationinfo.md)中的debug属性用于标识应用是否处于可调试状态，而非用于判断编译模式。其取值由配置文件决定，与打包时选择的编译模式无直接对应关系：

* [app.json5](../harmonyos-guides/app-configuration-file.md)中的debug字段：true表示应用可调试，false表示不可调试，缺省值为false。
* [build-profile.json5](../harmonyos-guides/ide-hvigor-build-profile-app.md)中的buildOption.debuggable字段：若app.json5未配置debug字段，则依据此字段判断，非release编译模式下缺省值为true，release编译模式下缺省值为false。

签名证书类型（debug/release证书）与编译模式（debug/release构建）是两个独立概念，二者均不直接决定debug属性的取值。请根据实际区分对象选用对应判断方式：

* 区分编译模式（debug/release构建）：使用Hvigor在编译构建时生成的BuildProfile类。
* 区分签名证书类型（debug/release证书）：使用ApplicationInfo的appProvisionType属性，取值为'debug'或'release'。
* 判断应用是否可调试：使用ApplicationInfo的debug属性。
