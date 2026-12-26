---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-get-pose-conversion
title: 运动跟踪介绍
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > 运动跟踪 > 运动跟踪介绍
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:43+08:00
doc_updated_at: 2026-04-24
content_hash: sha256:5baf519865a69aa06f58bf806667e87365cea3dbe31a46c0a6d84d0cea9b001b
---

AR Engine通过获取终端设备摄像头数据，结合图像特征和惯性传感器（IMU），计算设备位置（沿x、y、z轴方向位移）和姿态（绕x、y、z轴旋转），实现6自由度（6DoF）运动跟踪能力。

设备位姿描述了物体在真实世界中的位置和朝向。通过AR Engine，开发者可以实时获取设备在空间中任意时刻的位姿。

**图1** 6DoF运动跟踪能力示意图（红色线代表设备运动方向）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/XFoKPr3YR-6F3m-aqBJu9w/zh-cn_image_0000002843858433.png?HW-CC-KV=V1&HW-CC-Date=20261226T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DA17BD62D4C42BFBEB66FD1505AB2714C093A9543E30C5A9B1A89CC58801570)

## 世界坐标系与位姿示意

设备位姿一般在世界坐标系下进行表示。世界坐标系描述了真实物理空间中物体的绝对位置，其正方向如图2所示。

**图2** 世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/aNCcW1BXQJ28i6bptNDz-w/zh-cn_image_0000002843778453.png?HW-CC-KV=V1&HW-CC-Date=20261226T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEDD675351BD7C08419D294AFEEF60F81B723E6FB663DF9A6CE60BBCE81FDAC1)

AR Engine会自动完成世界坐标系初始化。

在AR Engine中，设备位姿由一个7维向量描述，包括旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/tLcSINjDQo6-7NxoQtAPBA/zh-cn_image_0000002815738662.png?HW-CC-KV=V1&HW-CC-Date=20261226T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=17124353C82175E86EA2E3661F25C5C5453E37D6FFCADAE3C6921FB8A1B63E09)和位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/6GYhNqWFQ0umejJTp1EELg/zh-cn_image_0000002815578692.png?HW-CC-KV=V1&HW-CC-Date=20261226T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=536DCE827E9414CAA4705539F0A09E25D588D5C2BCBFDEB43E861DCA510633F5)。其中旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/roEkHM0oTEK56y8wIu1toA/zh-cn_image_0000002843858435.png?HW-CC-KV=V1&HW-CC-Date=20261226T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=A32DAB6EEB1BB410E43080313836FF2CE457D3AD94C49A385AA27283CB0ECD03)是一组四元数，描述了设备相对于坐标原点的旋转状态；位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/FeVXiRFAR0WvYprNeC7r-g/zh-cn_image_0000002843778455.png?HW-CC-KV=V1&HW-CC-Date=20261226T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AC0C5F9A592037CA05662C12865B38252BB298F8DB536CDF37CE99E24EC4689)是一组三维向量，描述了设备相对于坐标原点的平移状态，如下图所示。

**图3** 设备位姿的旋转和平移变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/_Tz4ZcuqQJqsfmBmw579OQ/zh-cn_image_0000002815738664.png?HW-CC-KV=V1&HW-CC-Date=20261226T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=127CEB704EC71029B8620BE8AAD8956A9107670728341E8AD300AFBD0A7C5B05)

通过旋转分量和平移分量，可以描述设备在空间中任意时刻的位姿状态。
