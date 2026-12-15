---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-gameperformance-set-touch-area
title: 设置游戏触控区域（ArkTS）
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 游戏场景感知（可选） > 开发指导（ArkTS） > 设置游戏触控区域（ArkTS）
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:08+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:5733fdab58a648ccd49689450dc9872b5d1fe16c6d413e45ee6df15d1315a5e4
---

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/8dqPUglCSpWmD_GTZvnMhQ/zh-cn_image_0000002805986408.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=289A1B15A14004881B6F947CD5D5A693DBE95C05AC55D3DBA039E4AFE2BDEBBF)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/-JOfshJCS5-dFTtOUoEj7w/zh-cn_image_0000002834466089.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0CAAFF119503A88A42D419B1B129C8BCB0E1BCDF34A7DFF2655E46C34FDC798)
3. 采集结束后，点击“查看Trace”查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/cpAmfwJuQsSBy2iCvc9IgA/zh-cn_image_0000002806146338.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=C370EDBBAD8B90D77843EBCD70383E4A948A2F3DE33B81473F0CB9EDD60AB84F)
4. 在trace文件内搜索“thp”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/bM4AnTniQcWN0bKxAcF0lw/zh-cn_image_0000002834386097.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=50ED0FED0B9FA7ADD127AA34DBFBEE4663068B5E790E84E61533DEFE655A4686)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/GDhFRdslSaOUTBUjIA6YJQ/zh-cn_image_0000002805986410.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC36C52977EB9353ED94DD9EBA365248CB7FC0CD3CBA4D2681D0C8198D26B8A1)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/JbGQLsTVQom1pu4SVulSSg/zh-cn_image_0000002834466091.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB80CE5620B289CF3C49FEB01607A654402449871CB78F0C1B594078A120788E)
5. 在trace文件内搜索“aptouch\_daemon”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/aS1zUh_vTp-PuW1wrS5QSw/zh-cn_image_0000002834386097.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=B44ADE1A21201734EA42F66AFC8B14868D75A43901E989D514A2E61FDE79331E)打开对应的进程，并点击aptouch\_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/HTXkWalQTvmNO_RvDzQkSA/zh-cn_image_0000002805986410.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3E27152661EC7A07310566984CBF63CE69CED35D39743A6E18B9C71760B8816)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/R0De7XH0S1KUWV3edoVR0g/zh-cn_image_0000002806146340.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6F624FFAE95DBC62B1715FFE8F3946B1BE4F6653181F8FB33B94ECED5965AB6)
6. 在trace文件内搜索“mmi\_service”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/Fv1VqsjARl6UA_hnD_hgtw/zh-cn_image_0000002834386097.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFCB9C67D566DAC3EE168F49B66841A319D83658ECFE6F007EF1449190BDE1BC)打开对应的进程，并点击mmi\_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/68Rsget7Tc-i3XaXuFFbtw/zh-cn_image_0000002805986410.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFDFE44CCCC9DD6ABA1166F7C63191407DE3D08874A9D627C1AFE0699B04B8E7)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/D2erDGKRRY-g-VMoFlRvoQ/zh-cn_image_0000002834386099.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C005A4443E0D572BD24A8B063BE1C596755E3F76DD321D4670B68E0EE209D09)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/vyyaj6jeSMiotidzx9fo9w/zh-cn_image_0000002805986410.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FCA5082832D99712E40609B39317C160A45D666CD3E459F0FF931BB773ED021)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/iCOa27NpT1KmjNwYFhTeHA/zh-cn_image_0000002805986412.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=2643EF3A6B387BAA9A5E1B28CEF31B8667FF24609CF1981572AAB6E52045EA3E)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/aAQLSEBVQFygN2K7XxUiwg/zh-cn_image_0000002834466093.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=95FB4BA51CC5558854B7FD1AFFE4100B404B8DA9AAADEC235C8247A992F89F19)
