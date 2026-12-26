---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-5
title: 如何通过应用侧日志定位预加载问题
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 预加载 > 如何通过应用侧日志定位预加载问题
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:54+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:0ce3118c9a4cca175834c9dd9fc36ad9f7569a8e7114d9b32dd96b998a10e6e5
---

预加载的日志进程为“clouddevelopproxy”，日志过滤选择“No filters”。

下文列举几种场景下的日志提示信息：

* 场景一：系统服务在应用安装期间预加载数据成功

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/zi9x3_EjSoGKMtuRIhj5zw/zh-cn_image_0000002843858723.png?HW-CC-KV=V1&HW-CC-Date=20261226T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F0D2823F177449485D782749A3E914330FE0F308CB44C81F4FE91E3A700F219)

  预加载数据成功时日志会提示：http onSuccess code: 200，并且提示预加载的数据大小：get rsp data, len 47（单位为字节）。
* 场景二：应用调用getPrefetchResult接口获取预加载数据成功

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/dQNVJY3TToCt2_Sw0w1m1w/zh-cn_image_0000002843778743.png?HW-CC-KV=V1&HW-CC-Date=20261226T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2BB4F1243F7701B83794AA1E845449384B905446A060B51F286B5DD1377E02B)

  数据获取成功时，无Error级别日志，会提示OnGetPreloadCache: end status:0。
* 场景三：应用调用getPrefetchResult接口获取预加载数据失败

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/LqUiD-n6RuWdO5Eri2yJrg/zh-cn_image_0000002815738952.png?HW-CC-KV=V1&HW-CC-Date=20261226T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BAF3378F9CE221A6FF85389DE4EE909D6B0D294EE5BC2733FE1BE727CACCAB2)

  **问题现象**

  数据获取失败时，存在Error级别日志，会提示GetPreloadData get cache fail。

  **解决措施**

  出现此问题，可按照如下步骤排查和解决：

  1. 检查系统服务在应用安装期间预加载数据的日志。如果打印日志与上文场景一提示的日志信息不一致，则继续执行后续步骤。
  2. 确认是否存在多次调用安装预加载接口问题。安装预加载接口不支持多次调用。
  3. 排除以上原因后，检查日志中是否出现“appid \*\*\*\* is not in white list, to skip”或者“XXX Read timed out”。如果出现，请参考[运行应用时提示“appid \*\*\*\* is not in white list, to skip”](cloudfoundation-faq-3.md)或者[运行应用时报“XXX Read timed out”异常](cloudfoundation-faq-4.md)解决。
