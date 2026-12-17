---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-smooth-for-swipe-0413
title: 滑动过程流畅
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 附录 > 体检规则 > 滑动过程流畅
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:35+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:2a60e3e07401ca72f641268c9ac1e558a1c97c643570906eba2a6d6532554f28
---

## 规则详情

应用的滑动过程卡顿率≤5ms/s；满帧30FPS的游戏类、地图类和视频类的应用帧率应≥29FPS。

## 检测逻辑

* 开始时间：以APP\_LIST\_FLING滑动泳道为例，泳道的起点（如图标记1）。
* 结束时间：以APP\_LIST\_FLING滑动泳道为例，泳道的终点（如图标记2）。

  其他滑动泳道标记如下：

  H:APP\_SWIPER\_SCROLL

  H:WEB\_LIST\_FLING

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/3YIuc-giRfGbjcLyChLT_A/zh-cn_image_0000002793022476.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=37FE855C9FE19BF48ABDFE8D9BC517F1F5E4844AF9C109D5ED01D73EA7EC9E2E)

* 查找滑动泳道：H:APP\_LIST\_FLING，如果是web页面，找H:WEB\_LIST\_FLING。
* 刷新率：查找关键词H:RSHardwareThread::CommitAndReleaseLayers rate，如下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/hXTLIJ3PQ9Wg5LriKzqxcA/zh-cn_image_0000002821742425.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4D981C9304946EB328506E544582F7AE1E58B0CC40B0AFBF900D69094F7D770)
* 每帧标准时长(ms)：1000ms/刷新率。

  总时长(s)：在以上泳道时间范围内，总时长 =【最后一个“H:Waiting for Present Fence xxxx” 时间（如图标记2）】 - 【第一个“H:Waiting for Present Fence xxxx” 时间（如图标记1）】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/I8hvr8HWSB-YXE7HzTer-g/zh-cn_image_0000002821822417.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=D04BB4D4CE47B1D8C3C2EE7B1D7E39CCF480E647C28D392E49A51D886D44B860)
* 实际每帧时长：【下一个H:Waiting for Present Fence xxxx的起始时间（如图标记2）】 - 【当前H:Waiting for Present Fence xxxx的起始时间（如图标记1）】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/S5vGpOpZQ-CysTaIb8FBfQ/zh-cn_image_0000002821822419.png?HW-CC-KV=V1&HW-CC-Date=20261217T232734Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDF7A513BA96F6AC86C979E379D9776CE7C21C4BFCEF3A945757362CC36A51DB)

  每帧丢帧时间(ms)：max（【Waiting for Present Fence实际时长(ms)】- 【每帧时长(ms)】 \* 1.5 , 0）；即每帧耗时大于标准耗时1.5倍时则判定为丢帧。

## 计算逻辑

卡顿率(即流畅度) = 【每帧丢帧时间累计总和(ms)】/ 总时长(s)，须小于等于5ms/s。
