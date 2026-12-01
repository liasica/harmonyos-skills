---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-gameperformance-set-touch-area
title: 设置游戏触控区域（ArkTS）
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 游戏场景感知（可选） > 开发指导（ArkTS） > 设置游戏触控区域（ArkTS）
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:33+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:4034ad62be7e688d8ba495e94e4408b7120d5958779982ad376550b4b6ffb540
---

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/rtEpSbY7T9i5ck7EchoeSA/zh-cn_image_0000002826512643.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=D44412951081487348DE12E5F0B24D9DD4FE6E17C08D360EA52F998352BC7BEA)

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
    console.info(`Update game touch info succeeded.`);
    this.logText = 'Update game touch info succeeded.'
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`Update game touch info failed. errCode is ${error.code}, errMessage is ${error.message}`);
  this.logText = `Update game touch info failed. errCode is ${error.code}, errMessage is ${error.message}`;
}
```

**说明** 

如果发生折叠屏幕切换/屏幕旋转等事件，需要重新设置热区。

## 使用HiSmartPerf验证收益

您可以使用[HiSmartPerf](../AppGallery-connect-Guides/smartperf-tool-0000001873208929.md)工具查看游戏设置触控区域前后的性能变化，验证设置触控区域的收益。

1. 安装HiSmartPerf工具并完成准备工作，详情请参见[准备工作](../AppGallery-connect-Guides/smartperf-tool-preparation-0000001530990002.md)。
2. 点击“游戏性能分析 > CPU Trace”，进入CPU Trace页面设置trace采集配置。设置完成后点击“开始采集”，分别采集设置触控区域前后，在游戏内点击相同区域时的trace信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/_BgF63UJTne1TCW-4H-CYA/zh-cn_image_0000002798152648.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=B82299E110350CFD0673A5D216AD321FCFE99B89B4A00E7C2557913FC02C70B1)
3. 采集结束后，点击“查看Trace”查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/hQL2JvEBTUu67faPpBFZbw/zh-cn_image_0000002797992720.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=978E4006BB05557A038FCAF18C87FB9DF4EA945CE25564462A6569E51961D352)
4. 在trace文件内搜索“thp”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/AzErm0MaRxa9vUdvUECXpg/zh-cn_image_0000002826632587.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=840BA584C1FDFCFBD951011830154491E2CCDBA6ED45F9AA06733CFE5E43B519)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/tBFxMzgQQeiu5FiWIDQ2kw/zh-cn_image_0000002826512645.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0BA02179BDABC82038F1E3F62B21F84E478096EDEEBEB1C736570159B30522E)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/eb9Mx2HeS_m4NBg2id6EWQ/zh-cn_image_0000002798152650.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=3491BEBCE6FA8E4F14D375696DEF8EE76AD51A43C007F390EA4BCF164BB0B4B3)
5. 在trace文件内搜索“aptouch\_daemon”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/b36k31Y7RpS6E-K0iYogrw/zh-cn_image_0000002826632587.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=26A0BD4F0580DA2E59C7A2385E99488687FED40E22B3EF76D937F552F9C03014)打开对应的进程，并点击aptouch\_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/r_YcOLdRRlGuNqQvnVDEtg/zh-cn_image_0000002826512645.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1F3D22F35892E54E3AB4F84A6C2F3DF5F9220101DD53E4E80B290A4075F5AB8)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/kGbVaMKUR6KGzS6EuKl_2Q/zh-cn_image_0000002797992722.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=343C84DB01C1D89BAF294D813EBF17B2FD3E905ACA648DE087D595B367A067F8)
6. 在trace文件内搜索“mmi\_service”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/TDTPkInWTFy4VyLTQ2jTfA/zh-cn_image_0000002826632587.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=E82F49C43EEED590846BF9A77654C42C765A26C9772BE25D7B05B6303CA27F18)打开对应的进程，并点击mmi\_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/w7jYloZlRAmRpH7MkyK83g/zh-cn_image_0000002826512645.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CF1A741CF0781A4E0448930FE9F2DAE9DD3204CCD52D822E7CBBD0366622EDC)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/_8aJmo_vRTqmHTLTE7UF2w/zh-cn_image_0000002826632589.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DD033E5F6AE31C0D11ACBA2D98EF6643E987A3C09C326F9614765EA62B91E9E)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/1pJEsXJFRhWDohQQ7oMpaw/zh-cn_image_0000002826512645.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF32E9BB8846CCA55821104E965308F0379BA1481C5CA4420DB5268CCA7D7737)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/tZPeTVnhSzarWOee6Ir23g/zh-cn_image_0000002826512647.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=116F32507302BAB26DB207F65F15008757E97A6C83FEADC7131F785955AE3C3B)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/zR1lJfOIT4KwD7UMuCUTnQ/zh-cn_image_0000002798152652.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=5757DB397A1B2192DF76EE31C7AF7E252ADB8F3C2EFC4CEBC1B7EDFBBCD2C644)
