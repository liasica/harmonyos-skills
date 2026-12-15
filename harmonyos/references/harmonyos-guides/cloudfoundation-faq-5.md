---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-5
title: 如何通过应用侧日志定位预加载问题
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 预加载 > 如何通过应用侧日志定位预加载问题
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:07+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:73fa626fb588579573451b33fb1321cc9ac2471ec740cd498f87cb6ae13de5a8
---

预加载的日志进程为“clouddevelopproxy”，日志过滤选择“No filters”。

下文列举几种场景下的日志提示信息：

* 场景一：系统服务在应用安装期间预加载数据成功

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/YY5X2R-jTkaDnsAypwIOGA/zh-cn_image_0000002834386073.png?HW-CC-KV=V1&HW-CC-Date=20261215T145807Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C17B66C524F68A970E2FD3C5B452CE0C06821B19C21118E900081CF0CF5A312)

  预加载数据成功时日志会提示：http onSuccess code: 200，并且提示预加载的数据大小：get rsp data, len 47（单位为字节）。
* 场景二：应用调用getPrefetchResult接口获取预加载数据成功

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/yNeeJqivQrylAWyQDx7Scw/zh-cn_image_0000002805986386.png?HW-CC-KV=V1&HW-CC-Date=20261215T145807Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA7B7DE3B38A691DBD52A626D2C96BA4CFE91BE59733E152179C2635C2915EE2)

  数据获取成功时，无Error级别日志，会提示OnGetPreloadCache: end status:0。
* 场景三：应用调用getPrefetchResult接口获取预加载数据失败

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/e7dWJp_nTjGi1jtKs1_KLQ/zh-cn_image_0000002834466067.png?HW-CC-KV=V1&HW-CC-Date=20261215T145807Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD151A99AB3839140533BE5D4ECE1C2E9A936B57FBE4C235CCF7BE832929620B)

  **问题现象**

  数据获取失败时，存在Error级别日志，会提示GetPreloadData get cache fail。

  **解决措施**

  出现此问题，可按照如下步骤排查和解决：

  1. 检查系统服务在应用安装期间预加载数据的日志。如果打印日志与上文场景一提示的日志信息不一致，则继续执行后续步骤。
  2. 确认是否存在多次调用安装预加载接口问题。安装预加载接口不支持多次调用。
  3. 排除以上原因后，检查日志中是否出现“appid \*\*\*\* is not in white list, to skip”或者“XXX Read timed out”。如果出现，请参考[运行应用时提示“appid \*\*\*\* is not in white list, to skip”](cloudfoundation-faq-3.md)或者[运行应用时报“XXX Read timed out”异常](cloudfoundation-faq-4.md)解决。
