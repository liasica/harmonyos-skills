---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-get-pose-conversion
title: 运动跟踪介绍
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > 运动跟踪 > 运动跟踪介绍
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:56+08:00
doc_updated_at: 2026-04-24
content_hash: sha256:9654c7ac8bf808da4687015d6a578474a8582fa1564b07efb14bb3bb5a88a7d2
---

AR Engine通过获取终端设备摄像头数据，结合图像特征和惯性传感器（IMU），计算设备位置（沿x、y、z轴方向位移）和姿态（绕x、y、z轴旋转），实现6自由度（6DoF）运动跟踪能力。

设备位姿描述了物体在真实世界中的位置和朝向。通过AR Engine，开发者可以实时获取设备在空间中任意时刻的位姿。

**图1** 6DoF运动跟踪能力示意图（红色线代表设备运动方向）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/Y4PRaswgReKpzr9oMdsUdQ/zh-cn_image_0000002834385781.png?HW-CC-KV=V1&HW-CC-Date=20261215T145756Z&HW-CC-Expire=31536000000&HW-CC-Sign=01B110E39E78611A64C0FA6F8F10212A8778850C06C734222A2A2BD8B7632368)

## 世界坐标系与位姿示意

设备位姿一般在世界坐标系下进行表示。世界坐标系描述了真实物理空间中物体的绝对位置，其正方向如图2所示。

**图2** 世界坐标系示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/vE49HCbWT161bmYeDaNBXA/zh-cn_image_0000002805986092.png?HW-CC-KV=V1&HW-CC-Date=20261215T145756Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D59446E5AE2AE4C87614158FB43B0F38B1C1AD9B72FE406F25B5135481122A0)

AR Engine会自动完成世界坐标系初始化。

在AR Engine中，设备位姿由一个7维向量描述，包括旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/UP2cX6unScCQ9nTlhLN3hA/zh-cn_image_0000002834465773.png?HW-CC-KV=V1&HW-CC-Date=20261215T145756Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE4B91795BC96F26A763B14E2B2CBC3CA5CB8249C5C57121A28066846613E254)和位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/kRHJlrNcSuuj0C5V-Z9NlA/zh-cn_image_0000002806146022.png?HW-CC-KV=V1&HW-CC-Date=20261215T145756Z&HW-CC-Expire=31536000000&HW-CC-Sign=13D131A9CBE5020A1C499B3B308D67844CADD44A579E4AF6D37833A18A398EC1)。其中旋转量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/zg0a2u1ESjyKcJAHziLSAg/zh-cn_image_0000002834385783.png?HW-CC-KV=V1&HW-CC-Date=20261215T145756Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB5F5CB01E6EC5F34101395221D2011F94DA230AE4B4BC7804E066B96C236BDC)是一组四元数，描述了设备相对于坐标原点的旋转状态；位移量![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/zNxRBbp5TBOu-nX_Uwj3cQ/zh-cn_image_0000002805986094.png?HW-CC-KV=V1&HW-CC-Date=20261215T145756Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7C05B39CE0AC70B2EA5C4A094417E0468956A352C4F5659F9CB5FDF3E95324A)是一组三维向量，描述了设备相对于坐标原点的平移状态，如下图所示。

**图3** 设备位姿的旋转和平移变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/DzJzLpv6Rhm2wTED3HRnHA/zh-cn_image_0000002834465775.png?HW-CC-KV=V1&HW-CC-Date=20261215T145756Z&HW-CC-Expire=31536000000&HW-CC-Sign=849F8A3EE56EEB5EEB4DD819758968F13E29EA1E31F67BEC122507AD581E45A9)

通过旋转分量和平移分量，可以描述设备在空间中任意时刻的位姿状态。
