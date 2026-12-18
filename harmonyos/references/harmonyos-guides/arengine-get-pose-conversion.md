---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-get-pose-conversion
title: 运动跟踪介绍
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > 运动跟踪 > 运动跟踪介绍
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:20+08:00
doc_updated_at: 2026-04-24
content_hash: sha256:091516a2c9b6f71c34e98745fd9e597e11091216eed071149acb92f1b5453a25
---

AR Engine通过获取终端设备摄像头数据，结合图像特征和惯性传感器（IMU），计算设备位置（沿x、y、z轴方向位移）和姿态（绕x、y、z轴旋转），实现6自由度（6DoF）运动跟踪能力。

设备位姿描述了物体在真实世界中的位置和朝向。通过AR Engine，开发者可以实时获取设备在空间中任意时刻的位姿。

**图1** 6DoF运动跟踪能力示意图（红色线代表设备运动方向）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/5b0yDGZFS-aGpLK29kFLEg/zh-cn_image_0000002810364564.png?HW-CC-KV=V1&HW-CC-Date=20261218T232820Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEB3EABA9D03F104F4E3DA4692FC7E89E232DF7C5DBE5D8B25978839C10095BF)

## 世界坐标系与位姿示意

设备位姿一般在世界坐标系下进行表示。世界坐标系描述了真实物理空间中物体的绝对位置，其正方向如图2所示。

**图2** 世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/_Dtu_s_RRHKee03fQcyX4w/zh-cn_image_0000002838524461.png?HW-CC-KV=V1&HW-CC-Date=20261218T232820Z&HW-CC-Expire=31536000000&HW-CC-Sign=78B9EA4352D7ED275776685540451DBE0DC62D7C48059D4E69D4E2D0B3E380CE)

AR Engine会自动完成世界坐标系初始化。

在AR Engine中，设备位姿由一个7维向量描述，包括旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/R_NfTdyVSla61jgZOw0PyQ/zh-cn_image_0000002810524560.png?HW-CC-KV=V1&HW-CC-Date=20261218T232820Z&HW-CC-Expire=31536000000&HW-CC-Sign=500464BC6EEF9D5BC89E3FDB22BDFD8D062F6164087A8C679CB404BD33FAD070)和位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/Nn1rpJpVR3Kc2rMnTkfQcg/zh-cn_image_0000002838484493.png?HW-CC-KV=V1&HW-CC-Date=20261218T232820Z&HW-CC-Expire=31536000000&HW-CC-Sign=4299A6EC93254A673CD6C43D8B92F0AA97B996756DC18401571988FAB00554A3)。其中旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/euh6kUpXQXuufh79SU18uQ/zh-cn_image_0000002810364566.png?HW-CC-KV=V1&HW-CC-Date=20261218T232820Z&HW-CC-Expire=31536000000&HW-CC-Sign=D62DF2277920A5D03AB6A9FDBC3FF4726D0B3D60F1E2EF6A9D7F49D508932218)是一组四元数，描述了设备相对于坐标原点的旋转状态；位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/75t8XIFjSaaExh6rI2HK4A/zh-cn_image_0000002838524463.png?HW-CC-KV=V1&HW-CC-Date=20261218T232820Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FA0AEC59760974FAA6CC3CE7947D532C459F4CC5FC93C3C5293439FC0DEF71D)是一组三维向量，描述了设备相对于坐标原点的平移状态，如下图所示。

**图3** 设备位姿的旋转和平移变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/KWADB0dYT5iAGovp8DeykQ/zh-cn_image_0000002810524562.png?HW-CC-KV=V1&HW-CC-Date=20261218T232820Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CCDC7243B04328B8C1187122F52C97E55EAF3C7E5A72B0AA27E3D0383467F93)

通过旋转分量和平移分量，可以描述设备在空间中任意时刻的位姿状态。
