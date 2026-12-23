---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-smooth-for-swipe-0413
title: 滑动过程流畅
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 附录 > 体检规则 > 滑动过程流畅
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:46+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:4179db3b237dc5a779eba6405d5325f10cbd602a018b66ea0e5be32c65e146c5
---

## 规则详情

应用的滑动过程卡顿率≤5ms/s；满帧30FPS的游戏类、地图类和视频类的应用帧率应≥29FPS。

## 检测逻辑

* 开始时间：以APP\_LIST\_FLING滑动泳道为例，泳道的起点（如图标记1）。
* 结束时间：以APP\_LIST\_FLING滑动泳道为例，泳道的终点（如图标记2）。

  其他滑动泳道标记如下：

  H:APP\_SWIPER\_SCROLL

  H:WEB\_LIST\_FLING

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/6enqhTwOS5Ot5TE6Faw5lg/zh-cn_image_0000002838711633.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=219AA249E77E6DF236458ABB35D27294B13FFB1D16A655494C019FEAEBD43FC9)

* 查找滑动泳道：H:APP\_LIST\_FLING，如果是web页面，找H:WEB\_LIST\_FLING。
* 刷新率：查找关键词H:RSHardwareThread::CommitAndReleaseLayers rate，如下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/d8anSn4pQSWoJTGiUwY2Ow/zh-cn_image_0000002810431706.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=91CDBF55D6DBEC14A3C6E80604B4170533033F0E0B149F6C9B838293FA519E27)
* 每帧标准时长(ms)：1000ms/刷新率。

  总时长(s)：在以上泳道时间范围内，总时长 =【最后一个“H:Waiting for Present Fence xxxx” 时间（如图标记2）】 - 【第一个“H:Waiting for Present Fence xxxx” 时间（如图标记1）】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/5JXMDK5PRMSHCaon9Lqypg/zh-cn_image_0000002810591702.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BD0BC5B91CB00E7292E35A3190C0117C95B0987796567D7F6F3E8C3FEB7658D)
* 实际每帧时长：【下一个H:Waiting for Present Fence xxxx的起始时间（如图标记2）】 - 【当前H:Waiting for Present Fence xxxx的起始时间（如图标记1）】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/GA2hk-RiSOOsoGN9cQ-rrA/zh-cn_image_0000002838711629.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DE7B7462FE37758D789EF2AEF7596BA927E04A92D1A80518335DBE22A8431B2)

  每帧丢帧时间(ms)：max（【Waiting for Present Fence实际时长(ms)】- 【每帧时长(ms)】 \* 1.5 , 0）；即每帧耗时大于标准耗时1.5倍时则判定为丢帧。

## 计算逻辑

卡顿率(即流畅度) = 【每帧丢帧时间累计总和(ms)】/ 总时长(s)，须小于等于5ms/s。
