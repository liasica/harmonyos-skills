---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-gameperformance-set-touch-area-c
title: 设置游戏触控区域（C/C++）
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 游戏场景感知（可选） > 开发指导（C/C++） > 设置游戏触控区域（C/C++）
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:56+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:5ee55affc9aa6b9a11be77ac2cfd31f4adfcd5ac92ed8ebcdf00c3126d14f71c
---

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/_UaIbqN3RDi-wDGsnUqUBA/zh-cn_image_0000002843778765.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DC1A272C351796F82531CDDBB8DC6CA244C8CBD1A840B921A4C5FEF8D1E75C6)

1. 游戏启动后调用[HMS\_GamePerformance\_Init()](../harmonyos-references/gameservice-game-performance.md#hms_gameperformance_init)接口对游戏场景感知进行初始化。
2. 初始化成功后，游戏调用[HMS\_GamePerformance\_UpdateTouchInfo()](../harmonyos-references/gameservice-game-performance.md#hms_gameperformance_updatetouchinfo)接口向游戏场景感知上报游戏触控信息。
3. 游戏场景感知服务根据接收到的游戏上报的触控信息设置触控区域。

## 接口说明

具体API说明详见[GamePerformance](../harmonyos-references/gameservice-game-performance.md)。

| 接口名 | 描述 |
| --- | --- |
| [HMS\_GamePerformance\_Init()](../harmonyos-references/gameservice-game-performance.md#hms_gameperformance_init) | 游戏初始化接口，对游戏场景感知进行初始化。 |
| [HMS\_GamePerformance\_UpdateTouchInfo()](../harmonyos-references/gameservice-game-performance.md#hms_gameperformance_updatetouchinfo) | 更新游戏触控信息接口，用于上报游戏触控信息。 |

## 接入步骤

### 在 CMake 脚本中链接动态库

```c
target_include_directories(entry PUBLIC ${HMOS_SDK_NATIVE}/sysroot/usr/include)
target_link_directories(entry PUBLIC ${HMOS_SDK_NATIVE}/sysroot/usr/lib/aarch64-linux-ohos)
target_link_libraries(entry PUBLIC libgame_performance.z.so)
```

### 导入模块

导入Game Service Kit。

```c
#include <GameServiceKit/game_performance.h>
#include <cstdlib>
```

### 初始化

导入相关模块后，需先调用[HMS\_GamePerformance\_Init()](../harmonyos-references/gameservice-game-performance.md#hms_gameperformance_init)接口对游戏场景感知进行初始化。

**说明** 

HMS\_GamePerformance\_Init接口是调用其他接口的前提，如果未初始化或初始化失败，将无法调用其他接口。

```c
// 创建初始化参数
GamePerformance_InitParameters *initParameters = NULL;
HMS_GamePerformance_CreateInitParameters(&initParameters);

// 设置参数，所有SetXXX接口的第二个参数均为示例，请替换成实际参数
GamePerformance_ErrorCode appVersionSetCode =
    HMS_GamePerformance_InitParameters_SetAppVersion(initParameters, "1.0");

// 所有SetXXX接口，如果参数设置错误，将会返回错误码401；为确保参数设置无误，建议接收返回值并判断错误码
if (appVersionSetCode != GAME_PERFORMANCE_SUCCESS) {
    // 异常处理
}
HMS_GamePerformance_InitParameters_SetBundleName(initParameters, "com.example.demo");

// 初始化
GamePerformance_ErrorCode ret = HMS_GamePerformance_Init(initParameters);
if (ret != GAME_PERFORMANCE_SUCCESS) {
    // 异常处理
}

// 使用完释放内存
HMS_GamePerformance_DestroyInitParameters(&initParameters);
```

### 上报游戏触控信息

从API版本26.0.1开始，游戏场景感知服务支持上报游戏触控信息。

初始化成功后，可以通过调用[HMS\_GamePerformance\_UpdateTouchInfo()](../harmonyos-references/gameservice-game-performance.md#hms_gameperformance_updatetouchinfo)接口上报游戏触控信息，提升游戏触控响应速度。

```
// 创建触控信息
GamePerformance_TouchInfo *touchInfo = NULL;
HMS_GamePerformance_CreateTouchInfo(&touchInfo);

// 创建触控区域1
GamePerformance_TouchArea *area1 = NULL;
HMS_GamePerformance_CreateTouchArea(&area1);

// 设置触控区域1形状
HMS_GamePerformance_TouchArea_SetAreaShape(area1, static_cast<GamePerformance_TouchAreaShape>(0));
// 设置触控区域1坐标类型
HMS_GamePerformance_TouchArea_SetCoordinateType(area1, static_cast<GamePerformance_TouchAreaCoordinateType>(0));
// 设置触控区域1范围
HMS_GamePerformance_TouchArea_SetBoundary(area1, 0.0, 1.0, 0.8, 1.0);

// 把触控区域1添加到触控信息里
HMS_GamePerformance_TouchInfo_AddTouchArea(touchInfo, area1);

// 创建触控区域2
GamePerformance_TouchArea *area2 = NULL;
HMS_GamePerformance_CreateTouchArea(&area2);

// 设置触控区域2形状
HMS_GamePerformance_TouchArea_SetAreaShape(area2, static_cast<GamePerformance_TouchAreaShape>(0));
// 设置触控区域2坐标类型
HMS_GamePerformance_TouchArea_SetCoordinateType(area2, static_cast<GamePerformance_TouchAreaCoordinateType>(0));
// 设置触控区域2范围
HMS_GamePerformance_TouchArea_SetBoundary(area2, 0.8, 1.0, 0.0, 1.0);

// 把触控区域2添加到触控信息里
HMS_GamePerformance_TouchInfo_AddTouchArea(touchInfo, area2);

// 更新触控区域
GamePerformance_ErrorCode ret = HMS_GamePerformance_UpdateTouchInfo(touchInfo);
if (ret != GAME_PERFORMANCE_SUCCESS) {
    // 异常处理
}

// 释放内存
HMS_GamePerformance_DestroyTouchArea(&area1);
HMS_GamePerformance_DestroyTouchArea(&area2);
HMS_GamePerformance_DestroyTouchInfo(&touchInfo);
```

**说明** 

如果发生折叠屏幕切换/屏幕旋转等事件，需要重新设置热区。

## 使用HiSmartPerf验证收益

您可以使用[HiSmartPerf](../AppGallery-connect-Guides/smartperf-tool-0000001873208929.md)工具查看游戏设置触控区域前后的性能变化，验证设置触控区域的收益。

1. 安装HiSmartPerf工具并完成准备工作，详情请参见[准备工作](../AppGallery-connect-Guides/smartperf-tool-preparation-0000001530990002.md)。
2. 点击“游戏性能分析 > CPU Trace”，进入CPU Trace页面设置trace采集配置。设置完成后点击“开始采集”，分别采集设置触控区域前后，在游戏内点击相同区域时的trace信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/lZoXLo3PRGKVI7eGy_NcvA/zh-cn_image_0000002815738974.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB140E0F037F7D619FDAC0254B87E38D29C225900149B6AF3F82A7A40C0E3DBC)
3. 采集结束后，点击“查看Trace”查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/9O1LuWmbQDGvcvTUrioFJw/zh-cn_image_0000002815579004.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=F015828B327A95F4E7C464B9C0466565F1FB694D4AEB794C6B6B91BCB84ECA4C)
4. 在trace文件内搜索“thp”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/Zb4vxVZRQbmnQTsf4Q1LcA/zh-cn_image_0000002843858747.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D59B5EB3962E9136D2E8DFC6315FF4E9FC8DC5208D96D7CD7CC08E73F1B6B3F)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/dgv-2vCOSvC6v_DPoYb66Q/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CF9F37DC77AA4530F04B016633ADA7A7F100BE7D4EAA30E3200D80BE74B98FE)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/K-3SWzPcTmSU3VnEFU86gw/zh-cn_image_0000002815738976.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B32479CD86D5EA9F311BE94DB4E2144CE6AAF0CE524D415824117BB84DEA3E6)
5. 在trace文件内搜索“aptouch\_daemon”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/dx_QhZg1Swuoen-zwXvx-Q/zh-cn_image_0000002843858747.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=91FBDE9E717B0247F33618F2ED77EBDC963387FADF8DC1030FABA486F9189200)打开对应的进程，并点击aptouch\_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/NPmw3HkYQdyriWA30ObUSQ/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=C49324544B2A3DFBD2BB1B5B9A7F63BA194135B0BB88C9BA92FB2C2CD7B19E42)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/st6JqDT-Sj-DGJrF868QTA/zh-cn_image_0000002815579006.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=40EC15EFFC0ED9AEA330697B5F81318C4BFB5AE1BECF3E6F16415B8492024772)
6. 在trace文件内搜索“mmi\_service”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/5-t-9kvuSOetDfOQ9iLziw/zh-cn_image_0000002843858747.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=371CEC4597AFF2E8CED9E7799CB099FB5EE1AC3EEF3687C2EC1FDC12544F9980)打开对应的进程，并点击mmi\_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/tx_oarByR9uw0SA-WrDUGA/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=7779A49D4834EB403FFC64B992ABC372719F6EE5535CC2C372FD09B16F213FA7)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/nmgH_CPLT52dQIRzzY2a3w/zh-cn_image_0000002843858749.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=78837D6AC94149D7DE1E8F8089D82497068E1A15F3F58843029BDE2EAABE4F7E)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/sgP6rHUbQTONikYzrdj5tg/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9625918BFEBB3148249F920DAED05156084056B4894894CB00537F08ED83747)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/4b5H2tbmSz-4g7gBmNTW-g/zh-cn_image_0000002843778769.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=51F52A76E6A9978F08DCA2E8B75E0F86ECD7288D1A9543555A8FCBF10B58A4BE)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/_ddkXlP3QYmwSzLuvQKy0w/zh-cn_image_0000002815738978.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4FE979A4297A311BD267AE916045D4ACF55D214AB993041201A9207484562A2)
