---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-faq-3
title: 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > AR Engine常见问题 > 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:21+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:e1b6390b5bf24df533aa981355fb7c4b69d7d5ab49765069cec60a821fbdcf16
---

## 现象描述

使用环境跟踪能力时，如果输入图像中有反光、光线暗、有弱纹理（输入图像颜色变化小），识别到的点云数量会变少甚至没有，出平面时间也会变长或无法生成平面。

1. 反光：镜面，光滑的大理石地板等

   **图1** 镜面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/ys-OLL42TwaPF0QIimc5KA/zh-cn_image_0000002838484501.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232821Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3708F07D72DDBA14F02E16DF5A6A3D94378F648435829D0E8A71A65DB376C93)
2. 光线暗：夜晚的路面或摄像头遮挡等。

   **图2** 夜晚的路面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/fHktlrHrSFuC_2wYcvKuKA/zh-cn_image_0000002810364574.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232821Z&HW-CC-Expire=31536000000&HW-CC-Sign=357F18943B74E668B7CF140EE4A9101F08BC48E0A0ACBCBDB7F1B59D73337C3B)
3. 弱纹理：如单色柜子、单色桌面和墙面等。

   **图3** 墙面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/E5_ijgncScmsSkuIuF-BmA/zh-cn_image_0000002838524471.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232821Z&HW-CC-Expire=31536000000&HW-CC-Sign=7508CC8A0E4767F6F9AC43B3E0A9B05A5DF33D22C885DAC04F56D5A565DB1C60)

   **图4** 纯色的桌面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/4DroMP1qRMGkQLsq1-xlbA/zh-cn_image_0000002810524570.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232821Z&HW-CC-Expire=31536000000&HW-CC-Sign=77ECCD9D5233885A8E18AB9F4F0C96619258A61D94EFF6CC655D6E1AC905F752)

## 可能原因

AR Engine通过输入的图像数据进行平面上特征点的计算，如果输入图像数据中存在反光、光线暗和弱纹理，AR Engine计算后只能得到很少的点，而平面根据识别到的点云生成，因此会导致平面出现缓慢或无法出现的现象。

## 处理步骤

建议应用在持续无法获取点云或平面数据时，提示用户移动相机，避免画面中持续出现反光、光线暗或弱纹理。
