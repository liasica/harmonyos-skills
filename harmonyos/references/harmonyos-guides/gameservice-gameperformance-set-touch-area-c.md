---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-gameperformance-set-touch-area-c
title: 设置游戏触控区域（C/C++）
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 游戏场景感知（可选） > 开发指导（C/C++） > 设置游戏触控区域（C/C++）
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:34+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:fc7123a700607ddfe8768c5032b673f1a158e8cd3c31b1f2261e539e6605a00e
---

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/s8qRCesjS6ePIn3G72TCow/zh-cn_image_0000002826512643.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3D36F19E5ACEFD848F9CEE81B31F895E70698D80E4F8D5FE3D84D1CEAB49C97)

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

初始化成功后，可以通过调用[HMS\_GamePerformance\_UpdateTouchInfo()](../harmonyos-references/gameservice-game-performance.md#hms_gameperformance_updatetouchinfo)接口上报游戏触控信息，提升游戏触控响应速度。

```c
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
HMS_GamePerformance_UpdateTouchInfo(touchInfo);
 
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/vMGoKZuISXWqnPHdifqT6A/zh-cn_image_0000002798152648.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=E89FD984A33B4E1754A6DE80970D2B68169AD5D10E8BED4AECD2C837F7985CD5)
3. 采集结束后，点击“查看Trace”查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/S-bX5_b3SNaKt3izIjPmBg/zh-cn_image_0000002797992720.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AE49EA609D9A2202F247451443F0D1319CCE553E01144C9F34F955BC1EEB664)
4. 在trace文件内搜索“thp”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/xGhRlg1oSTiXSrNM2M_X4Q/zh-cn_image_0000002826632587.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B2DE563D7F946B4BABCB56C24CDAB9C543FB145D889103C9501B7F5E89520A9)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/5wXZQPMrTLm3YnmmPZwImA/zh-cn_image_0000002826512645.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DD70DAAE0A33191F817C89DAB407061BC4C18C72E00AAE1607877EFE4FD7680)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/I4ggmTGESzqMYhiSPDvfHQ/zh-cn_image_0000002798152650.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFDFEEBC78D84B40C88757F23073DEA3B21897B86A9BB4039FF2237B17425FE3)
5. 在trace文件内搜索“aptouch\_daemon”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/QaxCVBb1TB-GaX3owLN8yw/zh-cn_image_0000002826632587.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B6764AFE263873718B749A487979AF18C10CEC1C013A5B6CB5CEB0F503CFC5C)打开对应的进程，并点击aptouch\_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/kip9suZFRsOvsKujm_BjRA/zh-cn_image_0000002826512645.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F08C17CB9C95B1F4527C80D04E24E0A9B964FE01C899EA571F544585A73CEEE)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/EnOKYvTrSr69vJRNI3pjXg/zh-cn_image_0000002797992722.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2AB566D287A0F176B2AED893AC54D8A28FACA87881F6BDBB9DBBFE2337A30CC)
6. 在trace文件内搜索“mmi\_service”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/jnSc1reHT-e-1RoPCFAERw/zh-cn_image_0000002826632587.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9CFB8EF5DC356880E685C553F1DD515FE232D56E7275459A05B2D1AAB7A0675)打开对应的进程，并点击mmi\_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/83tBRsHbRtqtHDEB-ZhaZg/zh-cn_image_0000002826512645.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=C18A391BF822970760BB06C13E3B0572B23E3362569AE543051E218A802A89F8)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/3hUCnTMeS_e39EzGNvKK3A/zh-cn_image_0000002826632589.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E6F2E87C685D01C4993CB2F417F84AAE5EA578B3C0C6EB87C681645E4F98C1A)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/DtWe_L_wTN6eQxZ5HoFVYA/zh-cn_image_0000002826512645.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=76EDE182EC56CBE0AB122A14C7D01D383D2E48F976C6BDE715E59B7CA66DEF09)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/QPpYg2q7QiefuzHFwP1bQg/zh-cn_image_0000002826512647.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=0805ADB66455F158C307AEF81C60794CE470DB39E37DAD749BFFAC8796309723)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/_RM7E2gcRYCOHqQiNr6EBw/zh-cn_image_0000002798152652.png?HW-CC-KV=V1&HW-CC-Date=20261201T092033Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF0898509742DAF221745E2B9E051F327C362728FD0103DB0B2ED219B0138D25)
