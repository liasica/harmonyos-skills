---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-gameperformance-set-touch-area
title: 设置游戏触控区域（ArkTS）
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 游戏场景感知（可选） > 开发指导（ArkTS） > 设置游戏触控区域（ArkTS）
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:29+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:93622e5353730ce40e356dbcf98fb75b806a7b01ef8f99765c381027f156b9f4
---

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/x7ijebo-RoiIYdN_JZGORQ/zh-cn_image_0000002812586022.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A60E4BA148E42B536A6F42B5AC2C83FEE980A249E711CD4522922599DFB1AA9)

1. 游戏启动后调用[gamePerformance.init()](../harmonyos-references/gameservice-gameperformance.md#gameperformanceinit)接口对游戏场景感知进行初始化。
2. 初始化成功后，游戏调用[gamePerformance.updateGameInfo()](../harmonyos-references/gameservice-gameperformance.md#gameperformanceupdategameinfo)接口向游戏场景感知上报游戏触控信息。
3. 游戏场景感知服务根据接收到的游戏上报的触控信息设置触控区域。

## 接口说明

具体API说明详见[接口文档](../harmonyos-references/gameservice-gameperformance.md)。

| 接口名 | 描述 |
| --- | --- |
| [init](../harmonyos-references/gameservice-gameperformance.md#gameperformanceinit)(gamePackageInfo: GamePackageInfo): Promise<void> | 游戏初始化接口，对游戏场景感知进行初始化，通过Promise对象获取返回值。 |
| [updateGameInfo](../harmonyos-references/gameservice-gameperformance.md#gameperformanceupdategameinfo)<T extends BaseGameInfo>(gameInfo: T): Promise<void> | 更新游戏信息接口，主要用于上报游戏信息（包信息、配置信息、场景信息、网络信息和游戏触控信息等），通过Promise对象获取返回值。 |

## 接入步骤

### 导入模块

导入Game Service Kit及公共模块。

```typescript
import { gamePerformance } from '@kit.GameServiceKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';
```

### 初始化

导入相关模块后，需先调用[init()](../harmonyos-references/gameservice-gameperformance.md#gameperformanceinit)接口对游戏场景感知进行初始化。

**说明** 

init接口是调用其他接口的前提，如果未初始化或初始化失败，将无法调用其他接口。

```typescript
let gamePackageInfo: gamePerformance.GamePackageInfo = {
  messageType: 0,
  bundleName: 'com.example.demo', // 仅示例，请替换为实际的游戏包名
  appVersion: '1.0'
};
try {
  gamePerformance.init(gamePackageInfo).then(() => {
    // 初始化成功
    hilog.info(0x0001, 'demo', `Succeeded in initializing.`);
  });
} catch (error) {
  // 初始化失败
  let err = error as BusinessError;
  hilog.error(0x0001, 'demo', `Failed to initialize. Code: ${err.code}, message: ${err.message}`);
}
```

### 上报游戏触控信息

初始化成功后，可以通过调用[updateGameInfo()](../harmonyos-references/gameservice-gameperformance.md#gameperformanceupdategameinfo)接口上报游戏触控信息，提升游戏触控响应速度。

```typescript
let gameTouchArea: gamePerformance.GameTouchArea = {
  areaShape: gamePerformance.GameTouchAreaShape.RECTANGLE,
  coordinateType: gamePerformance.GameTouchAreaCoordinateType.NORMALIZED,
  xMin: 0.0,
  xMax: 1.0,
  yMin: 0.8,
  yMax: 1
};
let gameTouchInfo: gamePerformance.GameTouchInfo = {
  touchAreas: [gameTouchArea],
  messageType: 5
};
try {
  gamePerformance.updateGameInfo(gameTouchInfo).then(() => {
    // 更新游戏触控信息成功
    hilog.info(0x0001, 'demo', `Update game touch info succeeded.`);
  });
} catch (error) {
  // 更新游戏触控信息失败
  let err = error as BusinessError;
  hilog.error(0x0001, 'demo', `Update game touch info failed. errCode is ${err.code}, errMessage is ${err.message}`);
}
```

**说明** 

如果发生折叠屏幕切换/屏幕旋转等事件，需要重新设置热区。

## 使用HiSmartPerf验证收益

您可以使用[HiSmartPerf](../AppGallery-connect-Guides/smartperf-tool-0000001873208929.md)工具查看游戏设置触控区域前后的性能变化，验证设置触控区域的收益。

1. 安装HiSmartPerf工具并完成准备工作，详情请参见[准备工作](../AppGallery-connect-Guides/smartperf-tool-preparation-0000001530990002.md)。
2. 点击“游戏性能分析 > CPU Trace”，进入CPU Trace页面设置trace采集配置。设置完成后点击“开始采集”，分别采集设置触控区域前后，在游戏内点击相同区域时的trace信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/ohvlwW11QMeYhj3eU6hFtg/zh-cn_image_0000002812746026.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E4F1532908263E312A1B0EEDC5DDD8141E16EB2E6BE0B9D3E1890148C7A735F)
3. 采集结束后，点击“查看Trace”查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/UsfwX07gTAuC5DTcwfOdhA/zh-cn_image_0000002840745869.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=908829930DA8B4C9CB4BE252E095E37551304F1C7956914E0E58E29C71E10257)
4. 在trace文件内搜索“thp”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/ko1EoSg0S_WZkLYwTT8pWw/zh-cn_image_0000002840625879.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=346E312821928FFCADFB9A472C7E72E47D705AF07F846DD0C8A8E6A2F2FC7330)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/lfVU5MOIT9mFnbTmK5D4Uw/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=947D26080518BCE4402DAB453A6681AB0280EE5A48DF24BF6F80818CA754AF1D)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/DkOJXS8PRFWDntJrf752RA/zh-cn_image_0000002812746028.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ED5916A8539B30FFC4DBE31C42F75C59F28141ED9E024503063D6C3B3D99231)
5. 在trace文件内搜索“aptouch\_daemon”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/rXT3IWQJQs-8QElgNJubvQ/zh-cn_image_0000002840625879.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=98FE6C7E858B24A332C5868257951E06CA4A2821061DF0A5C2253FCBA62B1C3E)打开对应的进程，并点击aptouch\_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/h-rkYJ9yQlmAIPq0bk7qng/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1EF529948B8471D1C5FB0450EB3D6E8F6CCD9FEA050C3D5BE4195D0D3F5FE81)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/kGhzWd4YRlyIMP8_eYT37Q/zh-cn_image_0000002840745871.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAF6FDC59E7D090AF848A8B498E9554C315E73BDF943BF31B53FE1B43B89BC4F)
6. 在trace文件内搜索“mmi\_service”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/8uWh8MNAQ3a0PEq7Jgc6sg/zh-cn_image_0000002840625879.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA5916470616D6C15E089866732CC6381901CCEF4C2E68081B0D1AC788CBE41A)打开对应的进程，并点击mmi\_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/5CO4-DgvST-tELCKcOA27w/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=391CC2CD815FFE0DC3C320307783581E463294B361F5ECB07E0CA909F0DE6900)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/21qgODc4ShOPmAGUTV-g9Q/zh-cn_image_0000002840625881.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=A72E079A4A71CAD7F77E16EC9C8DD3E558A3A254CF0130C2A1CE2AD5F6E23347)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/VeI0zDVKT7Sp-MGQvIbPwA/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=E20E2FAB4DE229B5285246DCDE17078F25EE7D39F1BAC66A74DF50B8E08F2D7C)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/MvcCEEM7QYW52PVeVGZnxA/zh-cn_image_0000002812586026.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=F29AD30B595D87B4D2ACCCC9431F9CAEFBD6D89F5B72D80248F31861CCAFF33B)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/hbYC0IIiTz-CG_wSSUDfvA/zh-cn_image_0000002812746030.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=36D30C411E47AE0E983E1661F327108CEF76AF7288ADF6A64CDEF9F37DF84398)
