---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-gameperformance-set-touch-area-c
title: 设置游戏触控区域（C/C++）
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 游戏场景感知（可选） > 开发指导（C/C++） > 设置游戏触控区域（C/C++）
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:08+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:e0945aa5345b458d850ffe53795e792e971a99d0383302c461f899efe40340a4
---

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/vURpuFrvQYKrIEMYAq8Q1g/zh-cn_image_0000002805986408.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED47D90EDE378011A8DA5371C690418BE3B42B0C523851117A82D4409B7629DC)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/jvl2szwuQE-Phsx6zgJI3A/zh-cn_image_0000002834466089.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=129545917A5C0A454865F6F5E4112DD9899ED4BDAD592AE2F55469A2E6A75D0D)
3. 采集结束后，点击“查看Trace”查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/S366AS3lQc2832_RMJZ9TQ/zh-cn_image_0000002806146338.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B69EF4FBA6DF6917ED8E6C7CCA1A845DBC67B7DA154F20ADDE7B39D0CD6C7B7)
4. 在trace文件内搜索“thp”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/hnkMg5JTS2CvQ4eDdbyWQA/zh-cn_image_0000002834386097.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AE494D24EC01F8419A97434F5DDFC2A99D7CB961CB3B9E0E2BF6018EF232D53)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/q0-39B68SZKeL_VoAm7WPg/zh-cn_image_0000002805986410.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D86DB4BB500ECC65AA7372A2E2DE1EC11040279D827DA6AE04E6065BAE2066C)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/Tsd0lI2fTTOPWsZZG9FiAA/zh-cn_image_0000002834466091.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEB73144CA1AF14980C6C8D802D585935DD7D546C5808FF1E6541A427A169915)
5. 在trace文件内搜索“aptouch\_daemon”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/U4iF21YeTuSn2gYOH-uPGw/zh-cn_image_0000002834386097.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DD18D86E173325691C628CCCE50DBA3777905403B9CDA56E4E6249AE2040749)打开对应的进程，并点击aptouch\_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/NSK7E1FURm2lIe6Mkozv8Q/zh-cn_image_0000002805986410.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=56B8FFC50EB234F90EE764BF6D89ED82E488E8E84E73C87A94A2DEF20B72E853)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/Gn7pWjFLRXSnp5lEiiDnTQ/zh-cn_image_0000002806146340.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=07DDD420705A936CB205CE05C7F657C1FAE5D3ED5FF9720DAFD15CA9CFCA692D)
6. 在trace文件内搜索“mmi\_service”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/MEqCqLYTQtmBYQn6O9GP9A/zh-cn_image_0000002834386097.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E17F15133EAAF328E862A7BD46F8C46FD9E2FC3C1D447A202BD7CDBF5179CB0)打开对应的进程，并点击mmi\_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/p73SdZFRRWyCjeZnop5zWg/zh-cn_image_0000002805986410.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A4FC53AA6897205D69BA280E6BD204C7941ED5271A4C5C7CAE4D126D3BCE773)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/5jSN4lCuS-yDZhilBCOl-w/zh-cn_image_0000002834386099.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=01D8393F8BB9A0A5DEB78CD2C4864792AFE45941095DA200983C1E9D3442777C)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/zejn8Jh_QbirTg9WJKZkXQ/zh-cn_image_0000002805986410.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA16F914C5B43E2AFBCF48923E79B304EBC68FF770448F833DDD2BAA01A0A6AB)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/sXKh7SlaQdypiV9vOwrKjg/zh-cn_image_0000002805986412.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=93BB1F4389EE4F2172B9377C2D1442DF8621CBF97E8514E8BB5232150DCA0621)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/YDOCl9oIS26K_q8_YaP_jA/zh-cn_image_0000002834466093.png?HW-CC-KV=V1&HW-CC-Date=20261215T145808Z&HW-CC-Expire=31536000000&HW-CC-Sign=980E15DF8CD83C815DB725B59148242E53271BD0DF3A0CC287B4481CA851E604)
