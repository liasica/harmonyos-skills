---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-5
title: 如何通过应用侧日志定位预加载问题
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 预加载 > 如何通过应用侧日志定位预加载问题
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:27+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:1990cd4bb2021eac7b9d5d3a9f01a77c02817246f56160ce3509067f95b143c4
---

预加载的日志进程为“clouddevelopproxy”，日志过滤选择“No filters”。

下文列举几种场景下的日志提示信息：

* 场景一：系统服务在应用安装期间预加载数据成功

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/20bAYbhsRxSvUVmbG-p_Lg/zh-cn_image_0000002840625855.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=C70B14F07FD92021F6553341D9E91519090FF83F28CB56DA32B05CA15CC2814C)

  预加载数据成功时日志会提示：http onSuccess code: 200，并且提示预加载的数据大小：get rsp data, len 47（单位为字节）。
* 场景二：应用调用getPrefetchResult接口获取预加载数据成功

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/AsInOXlTRHOU7-2y_ZsEIw/zh-cn_image_0000002812586000.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=44556E7BD7B21681F6B7DDDF362FF2B844F85D8F3631720901893CBD5A20423B)

  数据获取成功时，无Error级别日志，会提示OnGetPreloadCache: end status:0。
* 场景三：应用调用getPrefetchResult接口获取预加载数据失败

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/TF9Y0s2GROS32G7NFqLqGA/zh-cn_image_0000002812746004.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=B89C57DE6236610623B41FF5DECD07F057997AD42998CB0B4D7B64516CD8F6D6)

  **问题现象**

  数据获取失败时，存在Error级别日志，会提示GetPreloadData get cache fail。

  **解决措施**

  出现此问题，可按照如下步骤排查和解决：

  1. 检查系统服务在应用安装期间预加载数据的日志。如果打印日志与上文场景一提示的日志信息不一致，则继续执行后续步骤。
  2. 确认是否存在多次调用安装预加载接口问题。安装预加载接口不支持多次调用。
  3. 排除以上原因后，检查日志中是否出现“appid \*\*\*\* is not in white list, to skip”或者“XXX Read timed out”。如果出现，请参考[运行应用时提示“appid \*\*\*\* is not in white list, to skip”](cloudfoundation-faq-3.md)或者[运行应用时报“XXX Read timed out”异常](cloudfoundation-faq-4.md)解决。
