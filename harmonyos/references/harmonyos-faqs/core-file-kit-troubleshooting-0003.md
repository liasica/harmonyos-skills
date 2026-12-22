---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/core-file-kit-troubleshooting-0003
title: 通过API获取文件系统总存储空间、空闲可用存储空间与手机存储内存显示不一致
breadcrumb: FAQ > 应用框架开发 > 本地数据和文件 > 本地文件管理 > 故障排查 > 通过API获取文件系统总存储空间、空闲可用存储空间与手机存储内存显示不一致
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:20+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:205b1eb1d6cc1a3c4f447f974a5c7c5b88a0cc3c44e6a9ff6b288c750de87eb8
---

## 问题现象

通过系统API读取到的存储空间数据（总空间、可用空间），与手机系统设置中显示的内存信息存在偏差，两者无法对应。例如在256G容量的设备上查询内置存储总容量，预期返回256G左右的容量，实际返回的容量只有213G左右，且多次获取返回的数值不一致，存在浮动；调用storageStatistics.getFreeSize接口获取内置存储可用空间时，接口返回的数值与设置中显示的可用空间数值也对不上。

## 定位过程

1. 查看手机设备内存大小。
2. 调用相关API获取相应大小。
3. 对比设备内存大小与API接口返回的大小是否一致。
4. 确认API接口返回的内存值是属于哪一部分的内存。
5. 多次调用同一API，记录并对比每次返回值是否一致；若返回值存在浮动，说明该值是调用时刻文件系统的瞬时状态，并非固定值。

## 分析结论

* getTotalSizeAPI获取的是沙箱目录可使用的大小，getFreeSize获取的是沙箱目录剩余可使用的大小，不是手机内存大小。三方应用只能通过statvfs.getTotalSize()与statvfs.getFreeSize()获取应用沙箱目录的内存大小。statfs.getTotalSize获取的是应用沙箱目录所在文件系统的空间，是用户可用分区的存储大小，不是设备物理存储的总容量，且该值是一个动态实时值，每次调用获取的都是调用那一刻文件系统的瞬时状态，因此多次获取返回值会有浮动。
* storageStatistics.getTotalSize接口获取的是完整的本地存储大小，即真实设备容量，为固定值。
* hidebug.getSystemMemInfo接口可以获取手机的运行内存情况，包括系统总的运行内存、系统空闲的运行内存、系统可用的运行内存。

## 修改建议

* 获取三方应用沙箱目录可使用的大小建议使用@ohos.file.statvfs模块的接口；
* 获取手机运行内存情况可以使用@ohos.hidebug模块的getSystemMemInfo接口获取。
* 获取设备内置存储总容量建议使用@ohos.file.storageStatistics模块的[storageStatistics.getTotalSize](../harmonyos-references/js-apis-file-storage-statistics.md#storagestatisticsgettotalsize15)接口（API 15+），该接口获取的是完整的本地存储大小（真实设备容量，固定值），详细说明可参考[应用及文件系统空间统计](../HarmonyOS-Guides/app-fs-space-statistics.md)。

可通过以下代码对比storageStatistics.getTotalSizeSync与statfs.getTotalSizeSync接口的返回值：

```ts
import { statfs, storageStatistics } from '@kit.CoreFileKit';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  aboutToAppear(): void {
    try {
      // 获取设备内置存储总容量（真实设备容量，固定值）
      let totalSize = storageStatistics.getTotalSizeSync();
      console.info(`getTotalSizeSync successfully: ${totalSize / 1e9}GB`);
      // 获取应用沙箱目录所在文件系统的空间（动态实时值）
      let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
      let path = context.filesDir;
      totalSize = statfs.getTotalSizeSync(path);
      console.info(`Succeeded in getting total size: ${totalSize / 1e9}GB`);
    } catch (err) {
      let error: BusinessError = err as BusinessError;
      console.error(`getTotalSizeSync failed. Code: ${error.code}, message: ${error.message}`);
    }
  }

  build() {
    // 省略页面布局代码
  }
}
```
