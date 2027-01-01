---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ability-kit-faq-0021
title: 应用签名与标识信息获取及排查常见问题
breadcrumb: FAQ > 应用框架开发 > 程序框架 > 程序框架（Ability） > 常见问题 > 应用签名与标识信息获取及排查常见问题
category: harmonyos-faqs
scraped_at: 2027-01-01T09:23:04+08:00
doc_updated_at: 2026-12-31
content_hash: sha256:1355e85f37e06cb0345e113058bb4cbd3994ce7e3befc521369e21930182cf0c
---

**Q：如何在应用程序当中获取应用签名信息？包括应用的appId、应用包的指纹信息、应用的唯一标识appIdentifier、应用的证书公钥。**

**A：**bundleManager.getBundleInfoForSelf接口返回值：

* appId: appId是应用的唯一标识，由包名、下划线和证书公钥的Base64编码组成。
* fingerprint：应用包的指纹信息，由签名证书通过SHA-256算法计算哈希值生成。使用的签名证书发生变化时，该字段也会发生变化。
* appIdentifier：appIdentifier是Profile文件中的一个字段，为应用的唯一标识，在应用签名时生成。
* certificate：应用的证书公钥。

代码参考如下：

```ts
import { bundleManager } from '@kit.AbilityKit';

@Entry
@Component
struct Index {

  build() {
    RelativeContainer() {
      Text('查询应用签名信息')
        .fontSize(25)
        .fontWeight(FontWeight.Bold)
        .alignRules({
          center: { anchor: '__container__', align: VerticalAlign.Center },
          middle: { anchor: '__container__', align: HorizontalAlign.Center }
        })
        .onClick(() => {
          let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_SIGNATURE_INFO;
          try {
            bundleManager.getBundleInfoForSelf(bundleFlags).then((bundleInfo:bundleManager.BundleInfo) => {
              console.info(`应用的appId：${bundleInfo.signatureInfo.appId}`);
              console.info(`应用包的指纹信息：${bundleInfo.signatureInfo.fingerprint}`);
              console.info(`应用的唯一标识：${bundleInfo.signatureInfo.appIdentifier}`);
              console.info(`应用的证书公钥：${bundleInfo.signatureInfo.certificate}`);
            }).catch((err: BusinessError) => {
              console.error(`code:${err.code}; message:${err.message}`);
            });
          } catch (err) {
            let error = err as BusinessError;
            console.error(`code:${error.code}; message:${error.message}`);
          }
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

**Q：签名过期后使用同一个CSR重新申请的证书与原证书是否一致呢？**

**A：**CSR公钥相同则新申请的签名证书同原证书可以认为是一致的。

**Q：调试证书和发布证书获取的appIdentifier是否一致。**

**A：**一致。

**Q：appId和appIdentifier有什么区别？**

**A：**appId是应用的唯一标识，由包名、下划线和证书公钥的Base64编码组成。由于appId和签名信息相关，如果签名证书的公钥更换，appId也会跟随变化。

appIdentifier是Profile文件中的一个字段，为应用的唯一标识，为云端统一分配的随机字符串。该ID在应用全生命周期中不会发生变化，包括版本升级、证书变更、开发者公私钥变更、应用转移等。但如果使用的IDE自动签名，那么appIdentifier为随机分配。

**Q：signatureInfo中的appId跟哪些因素有关？不同签名文件下的appId值是否相同？**

**A：**appId由包名、下划线和证书公钥的Base64编码组成。如果使用相同的.p12文件进行签名，即使一个是Debug包、一个是Release包，appId的值也是相同的。如果使用了不同的.p12文件（即不同的签名证书），由于证书公钥不同，appId的值会发生变化。

**Q：多次使用DevEco Studio自动签名功能，appId是否会保持一致？**

**A：**在同一台开发设备、同一个项目、未手动清除证书缓存的前提下，多次使用自动签名功能，appId会保持一致。DevEco Studio的自动签名功能会为每个项目生成唯一的调试证书并缓存到本地，后续自动签名操作复用同一证书，公钥不变，因此appId不变。但如果更换开发设备、手动删除证书缓存或使用不同的签名配置，appId会发生变化。

**Q：appIdentifier与应用包名是否是一对一的关系？通过应用包名能否得到应用的appIdentifier？**

**A：**appIdentifier是Profile文件中的一个字段，为应用的唯一标识，在应用签名时生成。appIdentifier与应用包名并非固定的一对一关系，无法仅通过包名得到，其取值与签名方式有关：

* 通过DevEco Studio工具自动签名生成时，appIdentifier字段是随机生成的，在不同的设备上签名或者重新签名均会导致appIdentifier字段不一致。
* 采用手动签名并通过AppGallery Connect平台申请证书时，申请调试Profile或发布Profile中的appIdentifier字段是固定的，该字段来源于AppGallery Connect创建应用时生成的APP ID，由云端统一分配。此时appIdentifier在应用全生命周期中不会发生变化，包括版本升级、证书变更、开发者公私钥变更、应用转移等。
* 若需在应用内获取appIdentifier，可调用[bundleManager.getBundleInfoForSelf](../harmonyos-references/js-apis-bundlemanager.md#bundlemanagergetbundleinfoforself)接口，指定GET\_BUNDLE\_INFO\_WITH\_SIGNATURE\_INFO标志，从返回的signatureInfo中读取。
