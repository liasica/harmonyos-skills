---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-get-pose-conversion
title: 运动跟踪介绍
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > 运动跟踪 > 运动跟踪介绍
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:19+08:00
doc_updated_at: 2026-04-24
content_hash: sha256:4feee290c2fc1b221693b9a7ea06317a0b3c0e3cd3c0b4b47b021be6d54ba97f
---

AR Engine通过获取终端设备摄像头数据，结合图像特征和惯性传感器（IMU），计算设备位置（沿x、y、z轴方向位移）和姿态（绕x、y、z轴旋转），实现6自由度（6DoF）运动跟踪能力。

设备位姿描述了物体在真实世界中的位置和朝向。通过AR Engine，开发者可以实时获取设备在空间中任意时刻的位姿。

**图1** 6DoF运动跟踪能力示意图（红色线代表设备运动方向）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/BmA331qzSCCo-dQreUsuTQ/zh-cn_image_0000002826632271.png?HW-CC-KV=V1&HW-CC-Date=20261201T092019Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAED492EC2AE9FF80A57D97E53FC5861564D6BB08795D2FD78F65E2C89741FCD)

## 世界坐标系与位姿示意

设备位姿一般在世界坐标系下进行表示。世界坐标系描述了真实物理空间中物体的绝对位置，其正方向如图2所示。

**图2** 世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/uWkMyZcNQVm8dZHLImCqmg/zh-cn_image_0000002826512331.png?HW-CC-KV=V1&HW-CC-Date=20261201T092019Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B72BA0BC48A02176BF4E12541D16FCD978C85BC4F93373601583892CFCBDC7B)

AR Engine会自动完成世界坐标系初始化。

在AR Engine中，设备位姿由一个7维向量描述，包括旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/s19rW3cZTD2qtanOaeagIg/zh-cn_image_0000002798152334.png?HW-CC-KV=V1&HW-CC-Date=20261201T092019Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE85C7AACF5DA23C128DA4A15B55B98DF3AF29AFFEFDDBE259A7FC151B0150AC)和位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/EYsgGHt0T6mpRHyePA8VLw/zh-cn_image_0000002797992406.png?HW-CC-KV=V1&HW-CC-Date=20261201T092019Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAE1831F2FC6BF99503A0E0CA351C9345F6D57D47654395C000969BDF481CE0E)。其中旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/B8EUqsQCQjuulC35Dy-wGQ/zh-cn_image_0000002826632273.png?HW-CC-KV=V1&HW-CC-Date=20261201T092019Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7B3E8727500C950BDCD63B868419BD636667EA12653586455BD6571FC60EC90)是一组四元数，描述了设备相对于坐标原点的旋转状态；位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/SLohYmckTWSAwOPQiF9gIw/zh-cn_image_0000002826512333.png?HW-CC-KV=V1&HW-CC-Date=20261201T092019Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E7ACC5AF1E2D9097A5C5AF4B9F6F7F76811F3876248B07870403617254F3F84)是一组三维向量，描述了设备相对于坐标原点的平移状态，如下图所示。

**图3** 设备位姿的旋转和平移变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/FD7_ftBBT1mUAfdpHtWXrA/zh-cn_image_0000002798152336.png?HW-CC-KV=V1&HW-CC-Date=20261201T092019Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE5A27F2C49FD57E626761E5B3F4C10CFCADA3BB5FDB161AA0E045B4648A4A17)

通过旋转分量和平移分量，可以描述设备在空间中任意时刻的位姿状态。
