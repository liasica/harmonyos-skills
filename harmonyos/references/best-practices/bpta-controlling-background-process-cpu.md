---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-controlling-background-process-cpu
title: 控制后台进程CPU使用率
breadcrumb: 最佳实践 > 功耗 > 应用功耗优化 > 后台任务低功耗 > 后台硬件资源合理使用 > 控制后台进程CPU使用率
category: best-practices
scraped_at: 2026-12-19T07:35:36+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:ebb92e47d5411034f70ed097f2173ba0c25e772f9d34e61ed7e6ab7226161896
---

CPU使用率表示进程在CPU上的运行时间占总时间的百分比，计算公式为：CPU使用率 = 运行时间 / 总时间。单核CPU使用率的最大值为100%，多核CPU使用率的最大值为核数乘以100%。例如，8核CPU使用率的最大值为800%。

系统将进程的任务调度到多个CPU核上，进程在所有核上运行的时间总和与总时间的比值即为该进程的CPU使用率。例如，1秒内进程在所有核上运行的总时间为1.1秒，则该进程的CPU使用率为110%。

## 约束

后台进程在10分钟内的单核CPU使用率不得超过80%。

短时任务后台进程CPU使用率约束：后台进程任务期间单核CPU使用率不得高于80%。

## 调测验证

1. 连接设备，打开命令行窗口，输入hdc shell进入设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/wKDDv9veSKi1Ju9MkXap3Q/zh-cn_image_0000002810551214.png?HW-CC-KV=V1&HW-CC-Date=20261218T233535Z&HW-CC-Expire=31536000000&HW-CC-Sign=F04B2440C8E04297C354F5788A67B5C1D471AF7FBCFA74300A8FB9BB25A33758)
2. 输入ps -ef | grep bundleName，查询应用使用率的进程号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/tAQ-Cab6S0yJnvz4MaeYTg/zh-cn_image_0000002810391208.png?HW-CC-KV=V1&HW-CC-Date=20261218T233535Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA7ADD643655B5FDEFB149B88DF4A32864086CBD3AE50E0D704CEE9A3A48CA97)
3. 输入：top -p xxx，查看对应进程的使用率。查询结果中，CPU列显示进程的实时使用率。其中，xxx是进程ID(PID)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/cZ5AClsxQ8qodHvxHE18vA/zh-cn_image_0000002838551129.png?HW-CC-KV=V1&HW-CC-Date=20261218T233535Z&HW-CC-Expire=31536000000&HW-CC-Sign=080F682F0EC25630798E9EE81F5C4E1C2D4CA598FC5865BC5B07F205555D5B6F)
