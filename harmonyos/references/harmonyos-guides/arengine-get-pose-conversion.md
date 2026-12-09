---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-get-pose-conversion
title: 运动跟踪介绍
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > 运动跟踪 > 运动跟踪介绍
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:27+08:00
doc_updated_at: 2026-04-24
content_hash: sha256:9dd2b1616cba7099802533f21f6c0ba66616d5f200d4d6feec0f7d7b8cf3ffbe
---

AR Engine通过获取终端设备摄像头数据，结合图像特征和惯性传感器（IMU），计算设备位置（沿x、y、z轴方向位移）和姿态（绕x、y、z轴旋转），实现6自由度（6DoF）运动跟踪能力。

设备位姿描述了物体在真实世界中的位置和朝向。通过AR Engine，开发者可以实时获取设备在空间中任意时刻的位姿。

**图1** 6DoF运动跟踪能力示意图（红色线代表设备运动方向）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/yVKkoPIXTwa-84GRuOpPJw/zh-cn_image_0000002829707673.png?HW-CC-KV=V1&HW-CC-Date=20261209T043827Z&HW-CC-Expire=31536000000&HW-CC-Sign=67FE90C5164903CE5F458A3E640F2646049AAABAF4BA84262548EEA02EE7F581)

## 世界坐标系与位姿示意

设备位姿一般在世界坐标系下进行表示。世界坐标系描述了真实物理空间中物体的绝对位置，其正方向如图2所示。

**图2** 世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/5i5SCN2bQXCQrm2tdMiJqQ/zh-cn_image_0000002829747613.png?HW-CC-KV=V1&HW-CC-Date=20261209T043827Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B8883131A9B916FC1A83F3EAFFFBBC0573739A690188F5C0D44B07502CC5EBF)

AR Engine会自动完成世界坐标系初始化。

在AR Engine中，设备位姿由一个7维向量描述，包括旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/aF2i7c44QIu1mHQoNLHkrg/zh-cn_image_0000002801307764.png?HW-CC-KV=V1&HW-CC-Date=20261209T043827Z&HW-CC-Expire=31536000000&HW-CC-Sign=38A95C0C71B6DCF8E64F447232CDE448145E20F550EB6D7708098F116E9845C8)和位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/Q5RZuKN5Sm2kFNLAhsBr4g/zh-cn_image_0000002801147818.png?HW-CC-KV=V1&HW-CC-Date=20261209T043827Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AD8B62D1E20D13D7B5FB44088745AAA645F532C3CCC5C945E0E5FF67CA82533)。其中旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/Z80i6TVYRFOdh2-a6Fm3rQ/zh-cn_image_0000002829707675.png?HW-CC-KV=V1&HW-CC-Date=20261209T043827Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C8F7E61F48BBB48CB9CF8F5F257352703A336A4A4B3E9602C1BBC1EDAE4584D)是一组四元数，描述了设备相对于坐标原点的旋转状态；位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/7qEptIdVSxubT_0-h1saiw/zh-cn_image_0000002829747615.png?HW-CC-KV=V1&HW-CC-Date=20261209T043827Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FB0075508ACA6F8AB9694A6EDA990CABDDEE3D38356FCF4B8849DAD8A9B7532)是一组三维向量，描述了设备相对于坐标原点的平移状态，如下图所示。

**图3** 设备位姿的旋转和平移变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/gRaBjB2-QrS5983md9xMvA/zh-cn_image_0000002801307766.png?HW-CC-KV=V1&HW-CC-Date=20261209T043827Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC70CE47D48A2828DABA7DEA1F1F42EEFD66342E1B6303AB2002F107372D3A2E)

通过旋转分量和平移分量，可以描述设备在空间中任意时刻的位姿状态。
