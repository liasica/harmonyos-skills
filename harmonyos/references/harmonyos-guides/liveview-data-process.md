---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-data-process
title: 设置数据处理位置
breadcrumb: 指南 > 应用服务 > Live View Kit（实况窗服务） > 开发准备 > 设置数据处理位置
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:34+08:00
doc_updated_at: 2026-04-30
content_hash: sha256:dbef947f24530235e9e894e3bf95c39f0fb353dfb6f8fa6899b14e51a8bbfbd2
---

若开发者要[通过Push Kit更新实况窗](liveview-update-by-push.md)，需要设置默认数据处理位置为“中国”，否则可能导致推送消息无法正常下发，从而影响通过Push Kit更新实况窗的功能。

在“项目设置 > 数据处理位置”页面设置数据处理位置，设置步骤如下：

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择“开发与服务”。
2. 在项目列表中点击需要设置数据处理位置的项目。
3. 进入“项目设置 > 数据处理位置”页面，点击“管理”。
4. 在“是否已启用”栏勾选“中国”，并在“是否设为默认”栏将中国设置为默认数据处理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/u6dclwnvRJmAEdUBzBaFew/zh-cn_image_0000002840745943.png?HW-CC-KV=V1&HW-CC-Date=20261225T000034Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5BB137D7F06F1D13160088B1609A5FDA9BC8AF0FD31574FAF6C1D9634F9783F)
5. 设置完成后，点击“保存”。

**说明** 

如果设置的数据处理位置与开发者的服务器位置不一致，或者设置的数据处理位置与应用所服务的用户所在地不一致，都会导致推送消息无法下发。
