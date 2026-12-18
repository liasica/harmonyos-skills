---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-gameperformance-set-touch-area
title: 设置游戏触控区域（ArkTS）
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 游戏场景感知（可选） > 开发指导（ArkTS） > 设置游戏触控区域（ArkTS）
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:35+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:195d349d79f6e58997903c6aaff2101b99d62bb4dbde78567c728b11d9bc18a3
---

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/9DYkr140T_Cz48okipyjLg/zh-cn_image_0000002838524775.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=16111CEC94A88AEE04DF2A7A3F4194AFF49E97469F14190E754117034D2BCA2A)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/cUXZMtjBROKLb8xhNLUS3g/zh-cn_image_0000002810524872.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=666CDAE96BD4A3113CE62696EECEAA5128FF2D2B3D6E529192FB8FC0FCFCF63A)
3. 采集结束后，点击“查看Trace”查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/3AHBCJ7QTWOlqUiXgSjTaA/zh-cn_image_0000002838484805.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E841BB257163F9A8C755FB7D0D6D569D9969DE16EDF89541C932917F5C2FF059)
4. 在trace文件内搜索“thp”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/g_RPKaF0TWGuNROA0QOszw/zh-cn_image_0000002810364878.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5C3C2222BF61E3EA473E2FFFB5F685856C67107383421E71EE6D5BC91846AC2)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/YTHit3f2RcuR3wkz4RKyYw/zh-cn_image_0000002838524777.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D246D28FCC6121C57EFD1B70AFF9D6ACBF76D5D70B5939C55913452F6990763)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/yGa_Gbp7QIumeh-4DeEYzQ/zh-cn_image_0000002810524874.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=87B5558BA553938FFE65BE5552A43AB52A7BE087CC1B3C5052758A1E79F82624)
5. 在trace文件内搜索“aptouch\_daemon”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/-Jk-LCDuQQGxwH8fRbjCvQ/zh-cn_image_0000002810364878.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC8C50A9777E96F0681F5CB8F21D382A31CB5D78DFAF90E67FB970E3653DDE73)打开对应的进程，并点击aptouch\_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/2kGCKm5cRuWqMqhQuhDq_w/zh-cn_image_0000002838524777.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBB73BAF948C53A7A22C10ADAA1ABDB3B38BF8AA4341808110ED09022D75D481)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/vwCgcpBASDqvzKmEIT2viw/zh-cn_image_0000002838484807.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3A9ACBE5101BD3B04B9E56C4A56CF955C654AD5CB93B51E586BECCADC16938E)
6. 在trace文件内搜索“mmi\_service”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/Jlhu4iucQ_Ky9q3sDhhSrQ/zh-cn_image_0000002810364878.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAE392CC810FAA7EC74FCE8BE9957AD1ED612AE1E3DB47F3FE0C1A3D0454D66A)打开对应的进程，并点击mmi\_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/6Y9M8Q2vTrO-OihAXSdz2A/zh-cn_image_0000002838524777.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CA51138665331137FA8C4C011782E61884361CC1A936636DC7A6259104F6597)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/e-Tc6j8qTx-3y5adoC0z2A/zh-cn_image_0000002810364880.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=54C3404EA794F905ED88F241B3AD47533941CBD535D51AB02912A96A356D0EA3)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/iatvmM1PQSK9uZhva8yvww/zh-cn_image_0000002838524777.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA6E24001720BA6231D1073E8543760EF387E663C6D941FA9691B356D0C67868)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/Vpq6j849QwmF2AxmlvipGw/zh-cn_image_0000002838524779.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=5881C1C09ADA747147F20CBECF8FC613A0F956F99384B591CCD98AD21BF47211)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/hWeH6FvvSHabDSMeqbakug/zh-cn_image_0000002810524876.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=836E2CE7BD58AD6281E38E871661655818F3D85F98D0F83788CB3C788C8896AD)
