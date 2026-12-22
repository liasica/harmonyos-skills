---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/account-kit-troubleshooting-0002
title: 未成年人模式状态同步与获取异常排查
breadcrumb: FAQ > 应用服务开发 > 华为账号服务（Account Kit） > 故障排查 > 未成年人模式状态同步与获取异常排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:59+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:1e066058bb40fc16dce22e33222aa0a812cdc141b674c31028e5b7bee438ea1f
---

## 应用内关闭青少年专区误关系统模式

### 问题现象

系统已开启未成年人模式，打开某小说应用，进入未成年人模式“青少年专区”，点击应用内“退出青少年专区”，跳转引导关闭了系统的未成年人模式，预期应该是仅关闭该应用的未成年人模式。

### 定位过程

点击应用内“退出青少年专区”时，在日志中检索关键字MINORS，通过如下日志推断出应用调用了系统的未成年人模式关闭接口leadToTurnOffMinorsMode。

```txt
C05320/com.example.app/huaweiId_framework_base  com.example.app  I     TurnOff:389# TurnMinorsMode begin TurnOff
C05320/com.example.app/huaweiId_framework_base  com.example.app  I     CheckSupportMinorsMode:324# CheckPrivate ret:0, type:0
C05320/com.example.app/huaweiId_framework_base  com.example.app  I     TurnOff:415# TurnMinorsMode end TurnOff
```

### 分析结论

应用内关闭“青少年专区”，错误调用了关闭系统的未成年人模式的接口，正常场景应该是调用关闭应用的未成年人模式的接口。

### 修改建议

1. 关闭应用的未成年人模式为推荐方案，相较于关闭系统的未成年人模式，单独关闭应用的未成年人模式更为灵活，且较符合用户体验预期。当前场景需要开发者在应用侧记录单独关闭状态（示例：userTurnOffFlag，记录用户是否主动关闭了应用的未成年人模式），便于后续与系统重新联动。如应用重新启动时：
   * 当应用查询到userTurnOffFlag为True，应用需保持应用的未成年人模式为关闭状态。
   * 当应用查询到userTurnOffFlag为False，应用需与系统进行联动。
2. 建议开发者在选择这种接入方式的时候，在界面上告知用户，当前仅关闭应用的未成年人模式，但系统的未成年人模式仍保持开启，避免用户误解。
3. 关闭应用的未成年人模式参考：[开发步骤](../harmonyos-guides/account-appself-turn-off-minorsprotection.md#开发步骤)。

## 获取未成年模式开启状态失败

### 问题现象

在系统未成年模式已经开启的情况下，应用内显示未成年模式未开启，并未获取正确的状态。

### 定位过程

根据代码关键词getMinorsProtectionInfoSync进行定位，发现应用并未调用getMinorsProtectionInfoSync()接口来获取未成年人模式的开启状态。

### 分析结论

应用并未调用getMinorsProtectionInfoSync()接口，导致查询未成年模式状态失败，与系统不同步。

### 修改建议

建议应用调用getMinorsProtectionInfoSync()接口进行查询，代码样例：

```ts
import { minorsProtection } from '@kit.AccountKit';

@Entry
@Component
struct minorsProtection1 {
  @State minorsProtectionMode: boolean = false;
  @State status: string = '';

  build() {
    Column() {
      Row() {
        Text('当前未成年模式开启状态：' + this.status)
          .fontSize(20)
          .margin(20)
      }
      .width('90%')

      Row() {
        Button('点击查询')
          .onClick(() => {
            this.minorsProtectionMode = minorsProtection.getMinorsProtectionInfoSync().minorsProtectionMode;
            this.status = this.minorsProtectionMode + '';
          })
      }
      .width('90%')
      .justifyContent(FlexAlign.Center)
    }
    .height('100%')
    .width('100%')
    .justifyContent(FlexAlign.Center)
  }
}
```
