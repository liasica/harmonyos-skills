---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-glossary
title: DevEco Profiler术语
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 附录 > DevEco Profiler术语
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:54+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:fbd9e0cffcda5f31b0c1b117738c406362a1572a44bd806ce9e5dfc5fa7fee9c
---

## 异步栈缝合

在异步回栈时，可单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/pIZh_OTqS3yVV0Zk41dnzA/zh-cn_image_0000002792863540.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2018C68147EC7AEF2127DCE615B5585E2D7E5AEFB146B2358B355F9C2EC78D0 "单击放大")按钮，配置异步栈嵌套层数和异步回栈层数。

如下图中的start\_malloc\_xxx\_work异步调用malloc\_xxx\_work，当开关未开启时，仅能回malloc\_xxx\_work栈帧；当开关开启后，支持回malloc\_xxx\_work栈帧和start\_malloc\_xxx\_work栈帧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/RO1Srfz_RhqMYoR4V0Ozpw/zh-cn_image_0000002821743447.png?HW-CC-KV=V1&HW-CC-Date=20261210T084754Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB79994733BD3B6A37125F9B76B2F728AB7F42C8A919CFA5114B0F4719B53C3E "单击放大")
