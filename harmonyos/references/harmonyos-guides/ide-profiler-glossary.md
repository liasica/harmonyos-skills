---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-glossary
title: DevEco Profiler术语
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 附录 > DevEco Profiler术语
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:25+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:c1412e125abe3c62929f4750d3faf5ed63598957c73e8e278eeeb886cf944196
---

## 异步栈缝合

在异步回栈时，可单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/kXggwU_gRBGgEuMZHImh6g/zh-cn_image_0000002792863540.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=572A3451CC8753244DE4A351393109F11663913E16EDA821371F67D5A6134D2E "单击放大")按钮，配置异步栈嵌套层数和异步回栈层数。

如下图中的start\_malloc\_xxx\_work异步调用malloc\_xxx\_work，当开关未开启时，仅能回malloc\_xxx\_work栈帧；当开关开启后，支持回malloc\_xxx\_work栈帧和start\_malloc\_xxx\_work栈帧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/VTcB_8PhQMmQRg-gk2XoBA/zh-cn_image_0000002821743447.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=2409326321AC19B2448265F23012521741C3BF4CD324D7E4E2BF0C6E453F0A92 "单击放大")
