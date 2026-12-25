---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-get-pose-conversion
title: 运动跟踪介绍
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > 运动跟踪 > 运动跟踪介绍
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:16+08:00
doc_updated_at: 2026-04-24
content_hash: sha256:a5fa49ccb6cd3058678bdaef233f1e2b8d04e16bf4777030ed56ac91161c88d2
---

AR Engine通过获取终端设备摄像头数据，结合图像特征和惯性传感器（IMU），计算设备位置（沿x、y、z轴方向位移）和姿态（绕x、y、z轴旋转），实现6自由度（6DoF）运动跟踪能力。

设备位姿描述了物体在真实世界中的位置和朝向。通过AR Engine，开发者可以实时获取设备在空间中任意时刻的位姿。

**图1** 6DoF运动跟踪能力示意图（红色线代表设备运动方向）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/G_JzJhPiQauLMXyMbxglsw/zh-cn_image_0000002840625565.png?HW-CC-KV=V1&HW-CC-Date=20261225T000016Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E944FF63EF5EF9A5C4644363789D02D6EF59C7D5598576DE7BFAE9337CF2780)

## 世界坐标系与位姿示意

设备位姿一般在世界坐标系下进行表示。世界坐标系描述了真实物理空间中物体的绝对位置，其正方向如图2所示。

**图2** 世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/lnNRBS8wSMWlSOgSYtxqmA/zh-cn_image_0000002812585708.png?HW-CC-KV=V1&HW-CC-Date=20261225T000016Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FEEBA9FA02DB5C95A9ECBE8DC89EC4D0FF15156E39E2B55CD61742246AC9977)

AR Engine会自动完成世界坐标系初始化。

在AR Engine中，设备位姿由一个7维向量描述，包括旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/FF2PcNS2TWmf3x0PoISnKA/zh-cn_image_0000002812745712.png?HW-CC-KV=V1&HW-CC-Date=20261225T000016Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1E8CA50D79A53E68208897F43A5890250AD192A639CDE8C7B97B056730F8810)和位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/50pYArWaTyWfdSBneGC7GA/zh-cn_image_0000002840745555.png?HW-CC-KV=V1&HW-CC-Date=20261225T000016Z&HW-CC-Expire=31536000000&HW-CC-Sign=321F25E59ED727881E3F52C4A05269310233DA9CE800A232EA23939C0523A2EA)。其中旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/SVAuEr2JRSi9b_v5n2S74w/zh-cn_image_0000002840625567.png?HW-CC-KV=V1&HW-CC-Date=20261225T000016Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C22A1BF4AB64F15CAB89BB550CD9339B52280BC833D3FF0C9541ABB634CBD67)是一组四元数，描述了设备相对于坐标原点的旋转状态；位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/OOgJHkhQTc68gJ_svr2LoA/zh-cn_image_0000002812585710.png?HW-CC-KV=V1&HW-CC-Date=20261225T000016Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD96C854EEE301C03738EEDEF3D550A7186180024E5464356342151ED0DF879E)是一组三维向量，描述了设备相对于坐标原点的平移状态，如下图所示。

**图3** 设备位姿的旋转和平移变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/3cL_fpKlQB-jdYKglXDA8g/zh-cn_image_0000002812745714.png?HW-CC-KV=V1&HW-CC-Date=20261225T000016Z&HW-CC-Expire=31536000000&HW-CC-Sign=94B762B8DF732E436097C72209347C1DC4301F7AB1665718044BA0E345F0D886)

通过旋转分量和平移分量，可以描述设备在空间中任意时刻的位姿状态。
