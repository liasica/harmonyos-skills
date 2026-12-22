---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/basic-services-kit-troubleshooting-0003
title: 应用内电量与系统电量显示不一致
breadcrumb: FAQ > 系统开发 > 基础功能 > 基础服务（Basics Service） > 故障排查 > 应用内电量与系统电量显示不一致
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:40+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:fd3d3d4fb4b9e7105008e5a4d85fdc760e0219a951c0f428e0378ddd4fac61b5
---

## 问题现象

应用右下角显示的电量与系统电量存在较大差异。例如，当手机系统显示电量为95%时，应用内部却显示约为30%。

## 定位过程

1. 通过全局搜索batteryInfo或batterySOC等关键词，确认哪些页面或组件使用了@ohos.batteryInfo模块来获取设备电量信息。
2. 检查是否有使用setInterval或setTimeOut周期性获取电量信息。
3. 是否在每次获取电量后修改应用内电量数据。需要在getBatteryInfo()调用后，将batterySOC的值传递给页面组件进行渲染。

## 分析结论

应用内部电量显示仅在页面初始化时获取一次，未随系统电量变化而动态更新，导致显示结果与实际系统电量不一致。

## 修改建议

为了使应用内部电量显示与系统电量保持一致，建议应用通过动态订阅系统的公共事件来监听电量信息的变化。

具体实现可参考以下代码：

```ts
import { batteryInfo, BusinessError, commonEventManager } from '@kit.BasicServicesKit';

@Entry
@Component
struct ScanLoopPage2 {
  @State batterySOC: string = '';
  // 用于保存创建成功的订阅者对象，后续使用其完成订阅及退订的动作
  private subscriber: commonEventManager.CommonEventSubscriber | null = null;
  // 订阅者信息
  private subscribeInfo: commonEventManager.CommonEventSubscribeInfo = {
    events: ['usual.event.BATTERY_CHANGED']
  };

  private sub() {
    // 创建订阅者回调
    commonEventManager.createSubscriber(this.subscribeInfo,
      (err: BusinessError, data: commonEventManager.CommonEventSubscriber) => {
        if (err) {
          console.error(`Failed to create subscriber. Code is ${err.code}, message is ${err.message}`);
          return;
        }
        console.info('Succeeded in creating subscriber.');
        this.subscriber = data;
        // 订阅公共事件回调
        commonEventManager.subscribe(this.subscriber,
          (err: BusinessError) => {
            if (err) {
              console.error(`Failed to subscribe common event. Code is ${err.code}, message is ${err.message}`);
              return;
            }
            this.batterySOC = `电量${batteryInfo.batterySOC}%`;
            console.info('监听到一次电池状态变化');
          });
      });
  }

  private unSub() {
    if (this.subscriber !== null) {
      commonEventManager.unsubscribe(this.subscriber, (err: BusinessError) => {
        if (err) {
          console.error(`Failed to unsubscribe. code is ${err.code}, message is ${err.message}`);
        } else {
          console.info(`Succeeded in unsubscribing.`);
          this.subscriber = null;
        }
      });
    }
  }

  aboutToAppear(): void {
    // 在合适的生命周期中开始订阅公共事件
    this.batterySOC = `电量${batteryInfo.batterySOC}%`;
    console.info(`当前电量：${batteryInfo.batterySOC}%`);
    this.sub();
  }

  aboutToDisappear(): void {
    // 在相应的生命周期回调中取消订阅，防止内存泄漏
    this.unSub();
  }

  build() {
    Column({ space: 20 }) {
      // 显示当前电量状态
      Text(this.batterySOC)
        .fontSize(18)
        .fontWeight(FontWeight.Bold)
        .textAlign(TextAlign.Center)
        .margin({ top: 20 });
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .backgroundColor('#f0f0f0');
  }
}
```
