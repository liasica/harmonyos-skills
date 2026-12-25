---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-faq-3
title: 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > AR Engine常见问题 > 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:17+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:9d1f433eb83eb579e3d138f3655b9fbbbc495968853cfe25c0d83a999ffbe3fa
---

## 现象描述

使用环境跟踪能力时，如果输入图像中有反光、光线暗、有弱纹理（输入图像颜色变化小），识别到的点云数量会变少甚至没有，出平面时间也会变长或无法生成平面。

1. 反光：镜面，光滑的大理石地板等

   **图1** 镜面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/oWEJpS9XTR6qNJh9pQMslg/zh-cn_image_0000002840745563.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000017Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F5F6B58418682E7710712F7DB0A4130DB8AE0E1A1C76B8639AA18A0D8212B53)
2. 光线暗：夜晚的路面或摄像头遮挡等。

   **图2** 夜晚的路面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/xpgPJ6MzQVKGnHoy9YufLQ/zh-cn_image_0000002840625575.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000017Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE32DA02549D0417067E2F0DA893A6ABCF77198777FFA4AA0D698E53C28ACD88)
3. 弱纹理：如单色柜子、单色桌面和墙面等。

   **图3** 墙面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/1UvIuPvjRVmeEleyC2lHnQ/zh-cn_image_0000002812585718.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000017Z&HW-CC-Expire=31536000000&HW-CC-Sign=828A3A907C18E9C57A248B1FE8BDE09B5105CBC26C61A54BE2CC5CB1403FEC83)

   **图4** 纯色的桌面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/5fnEw1_uR5C-PXqdPXfizQ/zh-cn_image_0000002812745722.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000017Z&HW-CC-Expire=31536000000&HW-CC-Sign=72008EED6F0922985E463F32CCCE95A6D7BD1C86FAC084545AFBE0831D3A8D20)

## 可能原因

AR Engine通过输入的图像数据进行平面上特征点的计算，如果输入图像数据中存在反光、光线暗和弱纹理，AR Engine计算后只能得到很少的点，而平面根据识别到的点云生成，因此会导致平面出现缓慢或无法出现的现象。

## 处理步骤

建议应用在持续无法获取点云或平面数据时，提示用户移动相机，避免画面中持续出现反光、光线暗或弱纹理。
