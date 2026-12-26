---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-gameperformance-set-touch-area
title: 设置游戏触控区域（ArkTS）
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 游戏场景感知（可选） > 开发指导（ArkTS） > 设置游戏触控区域（ArkTS）
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:56+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:cd5e96d66e48626437af9eff378b9642533789f446fab80d40e484ea88d16297
---

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/gnokSJcUQqy3x9nVkFLe9w/zh-cn_image_0000002843778765.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C35615BBD35D832D368719CA1E3D3F956EC156418E2EA1EE9DD216E8FFF5DC2)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/vDwBWPvrQjC9wp-W7EA5uA/zh-cn_image_0000002815738974.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=939635FDE19BEFFA2EA8166DDF8A1D1BE249CBEBFEF54BC7B88B1F582C08753E)
3. 采集结束后，点击“查看Trace”查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/DG6ZTTDoRni7zEVpYZmvnA/zh-cn_image_0000002815579004.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=52077D863DD6C25D83AC785821E6319E08506F61E4DB8BAABF601920D9334BF7)
4. 在trace文件内搜索“thp”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/8lnN7c6zTgeJC1veoPyzwA/zh-cn_image_0000002843858747.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=33636D128276C0E3793738A74E252667575426AC1156B9C7C8356845FE18E63A)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/L6aru8_pSIulKLoKPVMZXQ/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBFF3576A34A0C61C5CABE38FF658F2F5CF5AC2F3E4689E17DA2323E0C54282E)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/MPH9RCdXR3-aRGdJi0Ofcw/zh-cn_image_0000002815738976.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1D53D1AB78AFFC17A38777C11DA4AD459EFF103303BE3DF7D3D9A08C5898757)
5. 在trace文件内搜索“aptouch\_daemon”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/V4Ixy8FURGCTzqJyvvQ3PA/zh-cn_image_0000002843858747.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=71EEA836AED5291A4A5E56AA3E34B12835CABB48C2D019C59D08EE31E510996B)打开对应的进程，并点击aptouch\_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/mXnwQzYOTbKNqRNAbTUoCw/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5527659014127EA5001A84066DF360D95364A7B415A9215A127205806BD3DE1)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/uamy2u0MTIWWA9q6tpazfQ/zh-cn_image_0000002815579006.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1D15666522FCCF7E5AF8AFE97391182657A885B9D6CE5A627C385AB487F14D0)
6. 在trace文件内搜索“mmi\_service”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/WEkcqGhEQRiMbYuobhiMbg/zh-cn_image_0000002843858747.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B1E37DB563F358CF827C6E08F2D7C9C3207A2D9671E61EA61522D2B90DF13B6)打开对应的进程，并点击mmi\_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/rWey2L_ARyS2J1ZdSM850Q/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE6D63B8DB77FE180A1AECD3C1EFFCE47E1F3A9D80E5C75B35E72D978907145D)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/Fh_7VAWoTbOEJtCRMm1h-Q/zh-cn_image_0000002843858749.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4110B1382495D4C307737D64CABF4DA38D5209873E775BF1BFDD193F8177EA3)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/HYb8mcbcT_W63YCrifSs1g/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=43223599B7C04F5CD8524E9B4FD021A49A50774E65D180470502D65440B0F32E)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/sBn2_u8iQW6AcglRzFNbgQ/zh-cn_image_0000002843778769.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=19E9EDB18B10BB1AE61AEE0E0857B8B81648B38675702CC986501B56FDB1705E)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/JSoI1aBaSV-bRGUzl1RTDg/zh-cn_image_0000002815738978.png?HW-CC-KV=V1&HW-CC-Date=20261226T232855Z&HW-CC-Expire=31536000000&HW-CC-Sign=91E479DFDAE6A2F6BDC89FDC908F65D838ADA1CE4454DEF6F07E71F600A6D22A)
