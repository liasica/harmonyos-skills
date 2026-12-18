---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/car-check-application-start
title: 主动获取HiCar的连接状态
breadcrumb: 指南 > 系统 > 硬件 > Car Kit（车服务） > 获取HiCar连接状态 > 主动获取HiCar的连接状态
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:56+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:75d0ab2f60758d8b9bbde90c81278d1e72d1d87eee32e6b2f101134eee45b52a
---

## 场景介绍

生态应用可以通过主动获取智慧出行连接状态接口来获取HiCar的连接状态（如：判断应用是否在HiCar上拉起）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/j12diaSsQWmeHLgiuMmIbA/zh-cn_image_0000002838524247.png?HW-CC-KV=V1&HW-CC-Date=20261218T232756Z&HW-CC-Expire=31536000000&HW-CC-Sign=03F9D693057EF0A4A1BF2FBEA05442FC09FB54CF17FDBD22881018B0C60180D2)

## 接口说明

获取HiCar连接状态的接口如下：

| 接口名 | 描述 |
| --- | --- |
| [getSmartMobilityStatus](../harmonyos-references/car-smartmobilitycommon.md#getsmartmobilitystatus) | 获取智慧出行连接状态。 |

### SmartMobilityInfo事件名说明

SmartMobilityInfo状态（status）取值如下：

| **编号** | **状态** | **描述** |
| --- | --- | --- |
| 0 | IDLE | 空闲态。 |
| 1 | RUNNING | 运行态。 |

SmartMobilityInfo业务类型（type）取值如下：

| **编号** | 业务类型 | **描述** |
| --- | --- | --- |
| 0 | HICAR | HiCar。 |
| 1 | SUPER\_LAUNCHER | 超级桌面。 |
| 2 | CAR\_HOP | 流转。 |

SmartMobilityInfo业务数据（data）参数如下：

| **编号** | 参数 | **描述** |
| --- | --- | --- |
| 0 | DEVICE\_TYPE | 设备类型。 |
| 1 | DISPLAY\_ID | 业务所在的虚拟屏ID。 |
| 2 | IS\_PHONE\_DESKTOP | 当前是否在HiCar上显示手机桌面（仅在HiCar业务中展示）。 |

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { smartMobilityCommon } from '@kit.CarKit';
   import { UIAbility } from '@kit.AbilityKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   ```
2. 查询智慧出行连接状态。

   应用在适配HiCar时，可以实时查询接口来获取智慧出行连接状态（如：判断应用是否在HiCar上）。

   ```typescript
   export default class EntryAbility extends UIAbility {
     // ...
     isAppOnHiCar(): boolean {
       try {
         // 应用所在的屏幕id
         const currentDisplayId = this.context.config.displayId;
         // 获取SmartMobilityAwareness实例
         let awareness: smartMobilityCommon.SmartMobilityAwareness = smartMobilityCommon.getSmartMobilityAwareness();
         // 获取当前智慧出行连接状态
         let info: smartMobilityCommon.SmartMobilityInfo =
           awareness.getSmartMobilityStatus(smartMobilityCommon.SmartMobilityType.HICAR);
         const deviceDisplayId = Number(info.data['DISPLAY_ID']);
         if (currentDisplayId === deviceDisplayId) {
           // 表示应用在对应的设备屏幕上
           hilog.info(0x0000, 'testTag', 'app in on device screen');
           return true;
         }
       } catch (e) {
         // 捕获接口调用异常时的错误码并做相应处理
         hilog.error(0x0000, 'testTag', `get smart mobility status error, error code: ${e?.code}`);
       }
       return false;
     }
     // ...
   }
   ```
