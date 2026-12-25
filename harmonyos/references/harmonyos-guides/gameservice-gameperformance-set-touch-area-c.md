---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-gameperformance-set-touch-area-c
title: 设置游戏触控区域（C/C++）
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 游戏场景感知（可选） > 开发指导（C/C++） > 设置游戏触控区域（C/C++）
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:29+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:6adda7c5f48848cc24a11a1df7d88467531f2331cbe4c4bfbf0d0bca3287f23b
---

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/e7vQpTCuQsOcnl3mmFQe1g/zh-cn_image_0000002812586022.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DEC757408C80526ECD1E6F3186ED70B61084CFB8F56E2B9000574FEB57D50E7)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/JZILP3r4T-OdM-_ny5OMYA/zh-cn_image_0000002812746026.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=E731624244121BBC2CCE9875C8DBBB08AEB2670B3CA6A1E852384499484EFC37)
3. 采集结束后，点击“查看Trace”查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/HelttQMNTRCXazQ_Z9D60g/zh-cn_image_0000002840745869.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7E6EAC3F4C9D902F3511128D9FA50651B02C3C35E587135E7AB423F5B83B1A4)
4. 在trace文件内搜索“thp”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/kvN7csg0Ru-aCrkKgNLBkw/zh-cn_image_0000002840625879.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=67918C69AB8CD89A968D25FE6BDB4241E977612528BDF446B2AAF94362ABBFB7)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/-7f8QTqqQW6MOYs-Khuvlw/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F51807F207E410287AE157E77E7B19C1DF6A6268D7B7756A003EB89DA62DF7B)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/s2J8n-BiS1CHWVSbHF-r3A/zh-cn_image_0000002812746028.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=B92A5C15AC54C2F5298E838355BC7937C1959761434CDC7F44943F7C824E74B2)
5. 在trace文件内搜索“aptouch\_daemon”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/mSLmg3MqR-a6H9Dskioz_A/zh-cn_image_0000002840625879.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=36F5BA254EDC5221FD90C0B6D27A49A7705FDA5BECDCFBEE8FF1F09EBAEA6585)打开对应的进程，并点击aptouch\_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/dl6E5lp8Q4arTFy8asxDYA/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDFD092960D633DA9AA2786FCF11F779AFC78E173EED4CED165393F1C891F55A)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/1lvfiARtR_eEaHzsk6L3TQ/zh-cn_image_0000002840745871.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF5212E7D80F13A9E83EF1B6FE3C5AAE8353A012C3DC43B61227D63113EE93FE)
6. 在trace文件内搜索“mmi\_service”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/LpZqXAjHSaOXgQHZD_kBfQ/zh-cn_image_0000002840625879.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=0169C4B87C5DF93556C9EB4C6349A18DCE96B8CEABD1B86ABCA5E16F42E89A02)打开对应的进程，并点击mmi\_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/IkxgdL-yRTa2jYZ4e3y50g/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=313D33C0EB12123C3C55EA1B2FBC51288E9CA947D59C47E1B97A17923DAFDAF6)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/QzLk2-tjR6WHIJDqsfPC-Q/zh-cn_image_0000002840625881.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=126E690BA9FC05409B65561A1B37B6E2911B1C2A323C0B0FB0A4CD8DF90540CB)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/bREoMj-ARYe8v5rk6t9Fdw/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=64E6F3710E32C8F77911C8190172D475EE5E1D9250F83EBAA82924A80F397FC4)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/TwfynHiwS0yPsEOv-V_X-Q/zh-cn_image_0000002812586026.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=253874540D2C7396CA1EA513819ABB9E04C7AB47286C2D4E7CACE39D3C09C4FB)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/IUxln8lRR9KxQr1R8lDxYg/zh-cn_image_0000002812746030.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0EBCAC8DC4456CC5542FD873EDBB9BF713D74DEE01CDC544EE8A5D5ABE7C4C1)
