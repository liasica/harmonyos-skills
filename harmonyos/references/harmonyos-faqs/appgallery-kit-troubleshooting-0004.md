---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/appgallery-kit-troubleshooting-0004
title: 如何解决内部测试安装失败，报错误码17700018的问题
breadcrumb: FAQ > 应用服务开发 > 应用市场服务（AppGallery Kit） > 故障排查 > 如何解决内部测试安装失败，报错误码17700018的问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:b07dd2f7857e013d0a705c17895a9edd4a3c20def95dd1b94c44acef142f6d63
---

## 问题现象

在使用内部测试，进行安装时安装失败提示：17700018安装失败。根据文档了解到该错误码是由于安装HAP或者HSP时，依赖的模块不存在，但是无法确定是什么模块不存在，对于此类问题如何排查？

## 定位过程

定位步骤可以参考如下：

1. 当安装HAP或者HSP时，依赖的模块不存在。BundleInstaller.install就会抛出[17700018](https://gitee.com/openharmony/docs/blob/master/zh-cn/application-dev/reference/apis-ability-kit/errorcode-bundle.md#17700018-安装失败依赖的模块不存在)错误码。
2. 检查描述文件中HSP和HAP是齐全，所有依赖的module都需要配置到描述文件中。
3. 描述文件配置确认正常，检查应用是否使用了集成态HSP，[内部测试仅支持编译HAP和应用内HSP包](../app/agc-help-internal-test-build-app-0000002295372093.md)。

## 分析结论

* 17700018错误是由于安装HAP或者HSP时其依赖的模块不存在。需要在内部测试描述文件中补齐所有依赖的module.
* 应用开发过程中使用了集成态HSP，会导致对应的依赖无法安装报17700018的错误。

## 修改建议

1. 确认描述文件中应用依赖的所有module都已经按[配置规则](../app/agc-help-internal-test-release-app-0000002260691994.md)配置完成。
2. 如果应用使用了集成态HSP可以使用以下两种解决方案:

* 将TGZ格式共享包转换为.HAR格式并打包到HAP中，具体转换方法可以[参考文档](../doccenter-deveco-studio/ide-har-import.md)。
* 将集成态HSP转换为应用内HSP，在应用中通过内部测试证书打包。
