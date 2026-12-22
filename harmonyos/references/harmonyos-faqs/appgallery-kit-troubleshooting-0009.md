---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/appgallery-kit-troubleshooting-0009
title: 如何解决应用市场更新失败，报错code“17700073”的问题
breadcrumb: FAQ > 应用服务开发 > 应用市场服务（AppGallery Kit） > 故障排查 > 如何解决应用市场更新失败，报错code“17700073”的问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:d31a51c2ccd041b03bce7cf362b39403dbad657ead50f74975fea598e044d858
---

## 问题现象

已在手机上安装的应用，在应用市场更新失败，报错信息如下：

```txt
[AGDownload-DownloadHandler]:installApp return:{"isDeleteDownloadFiles":false,"costTime":164,"code":17700073,"message":"BusinessError 17700073: Failed to install the HAP because an application with the same bundle name but different signature information exists on the device."} data:"" cannotRemove:false
```

打开旧版本应用时未出现"应用更新"提示，手动更新时弹出报错窗口，提示"本地安装了未知来源的同包名应用，请先卸载后重试安装"。

## 定位过程

* 检查设备上是否已安装具有相同包名但签名信息不同的应用，导致安装失败。
* 检查设备上是否曾安装相同包名但签名信息不同的应用，并且在卸载时保留了数据，导致安装失败。
* 对旧上架包与新上架包分别执行验签，导出证书链和Profile后比对证书指纹，确认新旧版本签名是否一致。

## 分析结论

问题的原因是设备上存在相同包名但签名信息不同的应用，或者是相同包名但签名信息不同的应用在卸载时保留了数据。应用市场因签名不一致，无法将本地已安装的旧版本识别为在架应用的合法旧版本，因此不会弹出更新提示。

一般如下场景会出现签名不一致的情况：

* 本地安装的应用是自动签名通过IDE或者命令行安装的，更新版本从应用市场安装，这样会导致签名信息不一致。
* 本地安装的应用是通过应用市场安装的，但是开发者新上架的版本修改了签名信息，这样重新从应用市场安装也会导致签名信息不一致。

## 修改建议

* 卸载设备上相同包名的应用。
* 如果设备上存在相同包名但签名信息不一致的应用，并且在卸载时保留了数据，请先重新安装该应用，然后卸载时选择不保留数据。
* 若卸载后仍报错，进入设置检查隐私空间/多用户场景，将每个用户空间下的同包名应用全部卸载（卸载时不保留数据）。

进一步地，可通过以下步骤确认并修复签名问题：

1. 第一步：确认签名证书是否被修改。对旧上架包与新上架包分别执行验签，导出实际使用的证书链和Profile后比对证书指纹：

   ```shell
   java -jar hap-sign-tool.jar verify-app -inFile "entry-default-signed.hap" -outCertChain "outCertChain.cer" -outProfile "outprofile.p7b"
   ```

   用文本编辑器打开两份outCertChain.cer比对证书内容/指纹（SHA256/SHA1）：指纹一致表示证书未修改，报错来自测试机安装了调试包或其他来源包；指纹不一致表示新版本更换了证书，需回退使用原发布证书重新打包上架。
2. 第二步：固定签名配置。检查工程级[build-profile.json5](../harmonyos-guides/ide-hvigor-build-profile-app.md)的signingConfigs，确认上架包使用发布证书（.cer）+发布Profile（.p7b），且与在架旧版本为同一发布证书。可在开发者管理平台中，进入"证书、APP ID和Profile"→"证书"页面，比对发布证书指纹与本地签名所用证书是否一致。

   设备侧查看已安装应用签名信息（appId形式为"包名\_签名信息"，可用于与市场正式包比对）：

   ```shell
   hdc shell bm dump -n <bundleName>
   ```
