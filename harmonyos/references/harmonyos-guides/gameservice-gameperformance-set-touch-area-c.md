---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-gameperformance-set-touch-area-c
title: 设置游戏触控区域（C/C++）
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 游戏场景感知（可选） > 开发指导（C/C++） > 设置游戏触控区域（C/C++）
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:40+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:848cbb3ebb836d0bc0b880090c00d5f17f5cbe649c4c3302b389c8172c33462a
---

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/5ld-beddQsi-Jy9QDDWgeg/zh-cn_image_0000002829747931.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E2EA2D08EF055FD0EFEEE53CB0C42BC4BF329649151962DE61ECDA68AE0AFB3)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/jojDWiScQ5uOd6HohDgktg/zh-cn_image_0000002801308078.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=64BF772935CC26632DBC8C2E2C122B427EFAC204AEFFD3720DEAA45F3EF6DED4)
3. 采集结束后，点击“查看Trace”查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/Qz18Uot8SRyax7DczIep7g/zh-cn_image_0000002801148136.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=81A4455C10702D79FB6B990089A00604AAB84CBD50E5ED17D717321A026A51BA)
4. 在trace文件内搜索“thp”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/9-Jgo8QwQhq5_5i4uAT4nA/zh-cn_image_0000002829707991.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C4A94D7981DE3446F26E922258E7877865A49F6228D9BBB29BC73EDB4E02A6D)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/5_WNOWMPR9GiunfGb6ZgwA/zh-cn_image_0000002829747933.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A7877530B8E434A44FB5CEC6E1A8607EE9EAAA7C911C009596AD1B1ABCE8FD3)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/45PbdCrhRr6rVN_1y9vjcQ/zh-cn_image_0000002801308080.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=47CB4223BAF66F3CCB72AA040F06F0D08AA3D9D58D3985243F79976E91450B29)
5. 在trace文件内搜索“aptouch\_daemon”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/qPJt_SHMSH64waBx451r8A/zh-cn_image_0000002829707991.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=5726B4D7251659A43FC083C9FFF27D2C98B22FC03B90EA2387190979AEA9A9BF)打开对应的进程，并点击aptouch\_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/UBZ8eygVQu2UIEewUxcs_A/zh-cn_image_0000002829747933.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DCC237EE5612652978F6CDC77BF3BA693F077D4003B989902986A3A7362261A)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/ybAI2CVvRE6HDTsT6q7Vtw/zh-cn_image_0000002801148138.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F022155B07CACA01D84C6D0A8E446986FA5D9B4FC2068100FA2FAE7A6572EB1)
6. 在trace文件内搜索“mmi\_service”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/1UeE-_3URxyn0-vxhQZOLQ/zh-cn_image_0000002829707991.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=C64447B96CEBC71397DAE523D2049844C518F8A0314E4EC33CFE09F56BE29070)打开对应的进程，并点击mmi\_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/UCDkK7AfRWqiQfF9kDiYEQ/zh-cn_image_0000002829747933.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=96B3B4B3988E0509DAA1BE20675C9C96E78A4E951D10E73A8CBE8BFE4BDD2CE1)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/f84sgsTDS_aPDcn6tsHWKg/zh-cn_image_0000002829707993.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=771EBCB653860D11B0C896E7D71B266CC6B7DC6E5C1E31F749CDFE60C9F1D04B)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/H6Z8TgjDSliaQiml3AhkcA/zh-cn_image_0000002829747933.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BDFFF6A89EE867D90C54D51ECE8353244F5257CE940B06BF21A6D054E14A1B1)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/IvAqpj7wRUuFZJu8Tz5Cuw/zh-cn_image_0000002829747935.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=18C406D65B461E2A42529E0F27F51667E476FB1B751B8DA04CA73FBDF41E88D0)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/NMhqpJ2LRMO7oQPXEbuy9w/zh-cn_image_0000002801308082.png?HW-CC-KV=V1&HW-CC-Date=20261209T043839Z&HW-CC-Expire=31536000000&HW-CC-Sign=78D6ED364E7D3233A9809858AB1675828C731A35DA8542C4E8708315442C0B5A)
