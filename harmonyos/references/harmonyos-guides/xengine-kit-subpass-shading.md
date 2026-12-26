---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/xengine-kit-subpass-shading
title: Subpass Shading
breadcrumb: 指南 > 图形 > XEngine Kit（GPU加速引擎服务） > Subpass Shading
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:48+08:00
doc_updated_at: 2026-08-03
content_hash: sha256:a19ed8854e368d398cd49786277ee147fca3c9ad69e28d051ca3f90e5a1287f6
---

随着游戏场景的复杂化，越来越多的光照效果被应用到游戏场景中，随之也带来大量的光照计算以及带宽消耗。目前通过Tile-Based Deferred Rendering（TBDR）和Forward+等方法可以解决大量光照的渲染时间消耗，但是大量带宽的占用问题还是没有解决，Subpass Shading（子通道着色）能力主要减少计算过程中的读写从而减少带宽的占用。

下图说明Subpass Shading节省渲染通道1和Compute Pass从Device memory上面的一次读写带宽。

**图1** Forward+读取过程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/U1Tg3IMkQVyoo9BD-MFMeg/zh-cn_image_0000002843858575.png?HW-CC-KV=V1&HW-CC-Date=20261226T232847Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6EEEBA37C6C54448C7345C6BDA202CAF9A66528B3769C6B34809DD17C5F3D2C)

**图2** Subpass Shading读取过程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/rO394uz9TTWbc0X9UzFHcg/zh-cn_image_0000002843778595.png?HW-CC-KV=V1&HW-CC-Date=20261226T232847Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBEB2128051FEB328C8DF55DBE8A46B4BC180E8EC81039945CE785A986A87F65)

## 约束与限制

支持的设备类型：Phone，从5.0.2(14)版本开始，新增支持Tablet、PC/2in1设备，从5.1.0(18)版本开始新增支持TV设备。

## 接口说明

通过Vulkan扩展接口[VK\_HUAWEI\_subpass\_shading](https://registry.khronos.org/vulkan/specs/latest/man/html/VK_HUAWEI_subpass_shading.html)提供Subpass Shading API，该扩展支持在Subpass中使用Compute Shader，并在Compute Shader中使用SubpassLoad从Tile buffer中直接读取数据，可用于降低DDR带宽，适用于TBDR和Forward+管线。

Subpass Shading能力具体使用请参见[Demo（GPU加速引擎-Subpass Shading）](https://gitcode.com/harmonyos_samples/xengine-samplecode-subpass-shading-demo-cpp)。
