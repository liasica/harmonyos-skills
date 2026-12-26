---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-faq-3
title: 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面
breadcrumb: 指南 > 图形 > AR Engine（AR引擎服务） > AR Engine常见问题 > 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:44+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:02eccb004a9587523add308db56c2ef6608350ca6408f5efd35995fecd3e11f9
---

## 现象描述

使用环境跟踪能力时，如果输入图像中有反光、光线暗、有弱纹理（输入图像颜色变化小），识别到的点云数量会变少甚至没有，出平面时间也会变长或无法生成平面。

1. 反光：镜面，光滑的大理石地板等

   **图1** 镜面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/vlonLtaqSyKo-v62r-Ayiw/zh-cn_image_0000002815578700.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232843Z&HW-CC-Expire=31536000000&HW-CC-Sign=22F10E4EA2C523308367C756FB87F83DAFED7AE1C41258FA1F7FA8F4B7355CD1)
2. 光线暗：夜晚的路面或摄像头遮挡等。

   **图2** 夜晚的路面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/BViad0TtRaudDWBdBaBo4Q/zh-cn_image_0000002843858443.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232843Z&HW-CC-Expire=31536000000&HW-CC-Sign=F08527A76F908FBB1399AC6DB907C21FB1DDEC97B2D331B7C85A526BC29964FE)
3. 弱纹理：如单色柜子、单色桌面和墙面等。

   **图3** 墙面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/Zmef1pftRJW8zjbgW5E6QA/zh-cn_image_0000002843778463.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232843Z&HW-CC-Expire=31536000000&HW-CC-Sign=E78867BE8F5F68B09E50B679746EF9BF30F13D3EBFA0E085FE98394DECDD6103)

   **图4** 纯色的桌面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/UmKTYoiUSkKS4QdhmlSWHA/zh-cn_image_0000002815738672.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232843Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BDE7DDCCB0522D1496E4EC08472718B6E2426306DFF88EC5B7CABA7996C5908)

## 可能原因

AR Engine通过输入的图像数据进行平面上特征点的计算，如果输入图像数据中存在反光、光线暗和弱纹理，AR Engine计算后只能得到很少的点，而平面根据识别到的点云生成，因此会导致平面出现缓慢或无法出现的现象。

## 处理步骤

建议应用在持续无法获取点云或平面数据时，提示用户移动相机，避免画面中持续出现反光、光线暗或弱纹理。
