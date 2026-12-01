---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-faq-3
title: 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > AR Engine常见问题 > 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:20+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:f9ee9c6ad6cbdda02413ba5b986b59e7ee265164f82c2d86210bd144f57da0ab
---

## 现象描述

使用环境跟踪能力时，如果输入图像中有反光、光线暗、有弱纹理（输入图像颜色变化小），识别到的点云数量会变少甚至没有，出平面时间也会变长或无法生成平面。

1. 反光：镜面，光滑的大理石地板等

   **图1** 镜面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/3D3LgcBLTPWn9Fo-5ve_xg/zh-cn_image_0000002797992414.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092020Z&HW-CC-Expire=31536000000&HW-CC-Sign=76A699B9AF5F8061C00B006E65D1ECC388DC48B546A31056D9F07E40CE92912A)
2. 光线暗：夜晚的路面或摄像头遮挡等。

   **图2** 夜晚的路面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/7eSkXjt4S66dqU29KKY-VQ/zh-cn_image_0000002826632281.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092020Z&HW-CC-Expire=31536000000&HW-CC-Sign=B480A49DB792A6098D420B7F1F74987857A6EC4655531C0A0C1E05F78F942AE6)
3. 弱纹理：如单色柜子、单色桌面和墙面等。

   **图3** 墙面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/Yx8y8HLNQSG9p0Dsx61BXA/zh-cn_image_0000002826512341.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092020Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B809A9B6D5752D9ABB3C06B534BF692494AF672817B24B44FCAA9E53D83DE55)

   **图4** 纯色的桌面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/w2kMGsd5Rhyxs7F75zj5JQ/zh-cn_image_0000002798152344.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092020Z&HW-CC-Expire=31536000000&HW-CC-Sign=051A2F62DAC0277FB73ED7506725DA657CC312CD17BC8244E2F2E52ED8BF7890)

## 可能原因

AR Engine通过输入的图像数据进行平面上特征点的计算，如果输入图像数据中存在反光、光线暗和弱纹理，AR Engine计算后只能得到很少的点，而平面根据识别到的点云生成，因此会导致平面出现缓慢或无法出现的现象。

## 处理步骤

建议应用在持续无法获取点云或平面数据时，提示用户移动相机，避免画面中持续出现反光、光线暗或弱纹理。
