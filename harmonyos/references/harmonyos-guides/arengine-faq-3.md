---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-faq-3
title: 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > AR Engine常见问题 > 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:28+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:7036773a2e19dd49212a99174052ee094a199b5eea70adfa7808ff0389deadf7
---

## 现象描述

使用环境跟踪能力时，如果输入图像中有反光、光线暗、有弱纹理（输入图像颜色变化小），识别到的点云数量会变少甚至没有，出平面时间也会变长或无法生成平面。

1. 反光：镜面，光滑的大理石地板等

   **图1** 镜面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/nEI3AKdESsi1I-jlntCAxg/zh-cn_image_0000002801147826.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043828Z&HW-CC-Expire=31536000000&HW-CC-Sign=87FBD95B0017F3F34E1D94E756A405B32AF628A8C7E8C4778CA1B7A8BF052F42)
2. 光线暗：夜晚的路面或摄像头遮挡等。

   **图2** 夜晚的路面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/oebfejojT8-aVBlGn4CntA/zh-cn_image_0000002829707683.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043828Z&HW-CC-Expire=31536000000&HW-CC-Sign=935AE9E2170F71B7B31F8D8C8B7257E8BD80535CEE87D10B9980A079F57C6BB0)
3. 弱纹理：如单色柜子、单色桌面和墙面等。

   **图3** 墙面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/nN8HkCUrRz-3ijH9wgqnhA/zh-cn_image_0000002829747625.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043828Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDFE530D3AB5BCA45428992ED470AFE9764EAD5DB129CC83FF5F0BE30A4653B1)

   **图4** 纯色的桌面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/CE0ZDVknQySft5OJ28XI2A/zh-cn_image_0000002801307774.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043828Z&HW-CC-Expire=31536000000&HW-CC-Sign=51B06114767C739527B434054ADD937B4E2964E3521D5B0E2AACAB2F8C2B2F99)

## 可能原因

AR Engine通过输入的图像数据进行平面上特征点的计算，如果输入图像数据中存在反光、光线暗和弱纹理，AR Engine计算后只能得到很少的点，而平面根据识别到的点云生成，因此会导致平面出现缓慢或无法出现的现象。

## 处理步骤

建议应用在持续无法获取点云或平面数据时，提示用户移动相机，避免画面中持续出现反光、光线暗或弱纹理。
