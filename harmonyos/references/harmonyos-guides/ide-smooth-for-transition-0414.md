---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-smooth-for-transition-0414
title: 转场操作流畅
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 附录 > 体检规则 > 转场操作流畅
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:46+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:b46764e633437ecc97bbe2d50aeeca1896573f121f63184b7b20abf54d8bafe4
---

## 规则详情

应用内转场过程卡顿率≤0ms/s；滑动过程卡顿率：动效时间内累计丢帧时间/动效时长。

## 检测逻辑

* 开始时间：以ABILITY\_OR\_PAGE\_SWITCH转场泳道为例，泳道的起点（如图标记1）。
* 结束时间：以ABILITY\_OR\_PAGE\_SWITCH转场泳道为例，泳道的终点（如图标记2）。

  其他转场泳道标记如下：

  H:APP\_TRANSITION\_FROM\_OTHER\_APP

  H:APP\_TRANSITION\_TO\_OTHER\_APP

  H:APP\_SWIPER\_NO\_ANIMATION\_SWITCH

  H:APP\_TABS\_NO\_ANIMATION\_SWITCH

  H:APP\_TABS\_FLING

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/Y6bnjtBBRCOkMCocxdmm9A/zh-cn_image_0000002838711105.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A9922870C193EAA69553D335E27E74EB04D0F4794900D6AC3A0866874843AFF)

* 总时长(s)：【最后一个“H:Waiting for Present Fence xxxx” 时间（如图标记2）】 - 【第一个“H:Waiting for Present Fence xxxx” 时间（如图标记1）】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/VdEeyYK7SfC8GE78w5E7Iw/zh-cn_image_0000002838591095.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D64E41ED824B4E18D5C933D61C123F89D8D2F211E15C4DE4AA29134FEEDFA67)

* 每帧时长(ms)：1000ms / 刷新率。
* 刷新率：在泳道范围内查找关键词H:RSHardwareThread::CommitAndReleaseLayers rate，如下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/xim4MrSmSOmuX_ITWl1lFw/zh-cn_image_0000002810591178.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=58E83D087DFAD2DEA1D758E23040FF87C6F24D1261248496298A16F8E92A54D4)

* 每帧渲染实际耗时(ms)：【下一个H:Waiting for Present Fence xxxx的起始时间】 - 【当前H:Waiting for Present Fence xxxx的起始时间】如下图 【标记2 - 标记1】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/pLC5I74ITVSCf8Jb7Gq8nQ/zh-cn_image_0000002838711107.png?HW-CC-KV=V1&HW-CC-Date=20261223T001545Z&HW-CC-Expire=31536000000&HW-CC-Sign=7867C7C7C1310667F5AC0FCAB1E904A188CC4376D5E10511BA1E06E09CA38DB4)

* 每帧丢帧时间(ms)：max（【每帧渲染实际耗时(ms)】- 【每帧时长(ms)】 \* 1.5, 0）；即每帧耗时大于标准耗时1.5倍时则判定为丢帧。

## 计算逻辑

卡顿率=所有【每帧丢帧时间(ms)】/ 总时长(s)，卡顿率小于等于0ms/s。
