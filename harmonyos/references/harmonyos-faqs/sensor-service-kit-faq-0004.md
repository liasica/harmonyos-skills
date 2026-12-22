---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/sensor-service-kit-faq-0004
title: 如何实现接近身体自动灭屏的功能
breadcrumb: FAQ > 系统开发 > 硬件 > 传感器（Sensor Service） > 常见问题 > 如何实现接近身体自动灭屏的功能
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:43+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:4b4f2963368f0022aab04e13255d87489ee4a7d096e98456edd7e9d653774863
---

**Q：在接听电话的时候，手机靠近身体，为了避免误触，需要将手机灭屏，怎么实现？**

**A：**利用光传感器去判断手机与障碍物的距离，并依据与障碍物的距离发起亮灭屏的流程。

实现过程如下：

1. src/main/module.json5文件配置RunningLock权限：

   ```json
   {
     "name": "ohos.permission.RUNNING_LOCK"
   }
   ```
2. 创建一个接近光锁：

   ```ts
   runningLock.create('running_lock_test', runningLock.RunningLockType.PROXIMITY_SCREEN_CONTROL)
     .then((lock: runningLock.RunningLock) => {
       this.runLock = lock;
       this.runLock.hold(-1);
     })
     .catch((err: Error) => {
       console.error(`create running lock failed, err: ${err}`);
     });
   ```

完整代码：

```ts
import { runningLock } from '@kit.BasicServicesKit';

@Entry
@Component
struct RunningLockDemo {
  message: string = '接近光锁';
  private runLock: runningLock.RunningLock | null = null;

  build() {
    Column() {
      Text(this.message)
        .maxLines(10)
        .fontSize(50)
        .fontWeight(FontWeight.Bold)
        .alignRules({
          center: { anchor: '__container__', align: VerticalAlign.Center },
          middle: { anchor: '__container__', align: HorizontalAlign.Center }
        });
      Button('启用RunningLock').onClick(() => {
        this.runningLock();
      });
    }
    .height('100%')
    .width('100%');
  }

  runningLock() {
    runningLock.create('running_lock_test', runningLock.RunningLockType.PROXIMITY_SCREEN_CONTROL)
      .then((lock: runningLock.RunningLock) => {
        this.runLock = lock;
        this.runLock.hold(-1);
      })
      .catch((err: Error) => {
        console.error(`create running lock failed, err: ${err}`);
      });
  }
}
```
