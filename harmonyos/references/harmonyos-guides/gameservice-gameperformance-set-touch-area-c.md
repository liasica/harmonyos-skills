---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-gameperformance-set-touch-area-c
title: 设置游戏触控区域（C/C++）
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 游戏场景感知（可选） > 开发指导（C/C++） > 设置游戏触控区域（C/C++）
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:35+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:1d8ac0628732e4aeb17736322b858c4ce496c56928bf032902e6b4663ca52aca
---

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/D7owLBktTliBX9T10RLsFQ/zh-cn_image_0000002838524775.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC04F42E3D20A9B2E3FC2B3110E182194E411EA5697BEDBA7823BDC1B916240E)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/TwPsTwdvQNKFLWP4ayimlA/zh-cn_image_0000002810524872.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CB766793AA69E705EAE622FD1749BCE9FFA154E29857C57FB2CB5BBA53EA8E5)
3. 采集结束后，点击“查看Trace”查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/WFDSOZNHSduoXWjsTyZzzQ/zh-cn_image_0000002838484805.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D51CAE6D05A0A3EA1AD7A914B33BDABAEF02B1D9A151263326BC053BAD24C977)
4. 在trace文件内搜索“thp”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/T8ikvMgXRCKwy1WyYu98xw/zh-cn_image_0000002810364878.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE9EEE395714AFEA7837E5AFE13E92399C80677C7BA2E9DACD8F5CF5E776D4B3)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/33g7DB03TxOMAK35CEb1ZQ/zh-cn_image_0000002838524777.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=136155A190FAB9870825C9B8C63BEB6D7B011BDADA69EA7B7455CD19D9FD59E4)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/LmZWdFvLTMKBX_h6rATx8Q/zh-cn_image_0000002810524874.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDB30794A6CA655262E213E8776F8C94759FAB847647E88B78EF14BD77C3B726)
5. 在trace文件内搜索“aptouch\_daemon”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/HfBSS7K9QhK7TGtMmZwJCA/zh-cn_image_0000002810364878.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB32BC7F6FADCAE9B113F3B3A0986AADC492D8024162CEE696D385A9928E8C3A)打开对应的进程，并点击aptouch\_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/oTEbIhexTDmwkLNEn_Wxjw/zh-cn_image_0000002838524777.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B45E150D0A5C64C6D68AF0398FE47B095B29CB9A9FAEEE3B359FAA737F9D690D)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/lFZbsZBsQxKjuN_kZa5rcg/zh-cn_image_0000002838484807.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B67B1704572C77712C307BE27419867D7C1A6E4D279233D9E7385265E51C3260)
6. 在trace文件内搜索“mmi\_service”，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/etroFTueQt-hXd5nmWaR2Q/zh-cn_image_0000002810364878.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBEDA2A066AA580A9DB8AC47C330C29A947BF3A002ED06FF0B74A2CCD3A57B67)打开对应的进程，并点击mmi\_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/okT8okYDQMKOTLavsZhS2w/zh-cn_image_0000002838524777.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E138EE48FACC22E32095FE19CDF5FAF38F66524DC6FBB86F0DC5E4539AC74EF6)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/OOYMnuGSSqCBZU4BYKUi8A/zh-cn_image_0000002810364880.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3E5DDC7767197CABDF8E3FAA897E38CF6C185F0DE74E02CEB3ED8EE89443722)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/27OQ_OioQaKNAQcNX-9kNg/zh-cn_image_0000002838524777.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D819E7E3780610CF72E2EDF1C1F0BA85DB55501B288588D0F3F36EC88BBC5012)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/J_NsQCGSS_-2l4eWEtkaPQ/zh-cn_image_0000002838524779.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C7EA5F850701DA6549B63D10E51BC7F9174F155E4892D991CFC11E220649A2C)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/rScF1o6ESSWnfY_BQizq7w/zh-cn_image_0000002810524876.png?HW-CC-KV=V1&HW-CC-Date=20261218T232835Z&HW-CC-Expire=31536000000&HW-CC-Sign=676D1C9B91223C02A792FFFB5C2608F907C0F484D2D8CE862B9E48D590098B3E)
