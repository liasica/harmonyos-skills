---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-smooth-for-swipe-0413
title: 滑动过程流畅
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 附录 > 体检规则 > 滑动过程流畅
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:39+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:ba211aa71e8bc53d47909f5b2418b138c0152d85a7d55e975b1d119efac006b4
---

## 规则详情

应用的滑动过程卡顿率≤5ms/s；满帧30FPS的游戏类、地图类和视频类的应用帧率应≥29FPS。

## 检测逻辑

* 开始时间：以APP\_LIST\_FLING滑动泳道为例，泳道的起点（如图标记1）。
* 结束时间：以APP\_LIST\_FLING滑动泳道为例，泳道的终点（如图标记2）。

  其他滑动泳道标记如下：

  H:APP\_SWIPER\_SCROLL

  H:WEB\_LIST\_FLING

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/oEgYhlafS4q5OcaGEOFLFw/zh-cn_image_0000002793022476.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=414AEB94326016E59EC6B901397FABB11C980E5077763EC6B6E5B068C79E4C2B)

* 查找滑动泳道：H:APP\_LIST\_FLING，如果是web页面，找H:WEB\_LIST\_FLING。
* 刷新率：查找关键词H:RSHardwareThread::CommitAndReleaseLayers rate，如下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/ZCQczvzUT4qF1IT8dWB0zg/zh-cn_image_0000002821742425.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=949A7A6B57EEDDB8B9F35944D67DC7CF0730936DA115F8EFF81C080D6D8016FB)
* 每帧标准时长(ms)：1000ms/刷新率。

  总时长(s)：在以上泳道时间范围内，总时长 =【最后一个“H:Waiting for Present Fence xxxx” 时间（如图标记2）】 - 【第一个“H:Waiting for Present Fence xxxx” 时间（如图标记1）】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/tf8hBsmMT12DaBAwlsPlZw/zh-cn_image_0000002821822417.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D3DD1B0F3D1504FFD443ACD55B76837DDCFA84C194608B966826588371B906F)
* 实际每帧时长：【下一个H:Waiting for Present Fence xxxx的起始时间（如图标记2）】 - 【当前H:Waiting for Present Fence xxxx的起始时间（如图标记1）】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/ykLAaZu7TOWdWQCg6aDwRA/zh-cn_image_0000002821822419.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA1EC758A24C76AB9738DA80CE51AAF0B8DB9E744D23F4DB2D867D34A95467E7)

  每帧丢帧时间(ms)：max（【Waiting for Present Fence实际时长(ms)】- 【每帧时长(ms)】 \* 1.5 , 0）；即每帧耗时大于标准耗时1.5倍时则判定为丢帧。

## 计算逻辑

卡顿率(即流畅度) = 【每帧丢帧时间累计总和(ms)】/ 总时长(s)，须小于等于5ms/s。
