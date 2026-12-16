---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-controlling-background-process-cpu
title: 控制后台进程CPU使用率
breadcrumb: 最佳实践 > 功耗 > 应用功耗优化 > 后台任务低功耗 > 后台硬件资源合理使用 > 控制后台进程CPU使用率
category: best-practices
scraped_at: 2026-12-16T17:15:24+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:59d4154c02d7a3578d170fdb35ed933e2dbd51ae469f00b5e97ac0f71ebaeae3
---

CPU使用率表示进程在CPU上的运行时间占总时间的百分比，计算公式为：CPU使用率 = 运行时间 / 总时间。单核CPU使用率的最大值为100%，多核CPU使用率的最大值为核数乘以100%。例如，8核CPU使用率的最大值为800%。

系统将进程的任务调度到多个CPU核上，进程在所有核上运行的时间总和与总时间的比值即为该进程的CPU使用率。例如，1秒内进程在所有核上运行的总时间为1.1秒，则该进程的CPU使用率为110%。

## 约束

后台进程在10分钟内的单核CPU使用率不得超过80%。

短时任务后台进程CPU使用率约束：后台进程任务期间单核CPU使用率不得高于80%。

## 调测验证

1. 连接设备，打开命令行窗口，输入hdc shell进入设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/Bz0kyQlUQ4-tUu_JRcFx-Q/zh-cn_image_0000002835662589.png?HW-CC-KV=V1&HW-CC-Date=20261216T091524Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FED99D9C1879613FA5FE015BF4688DB37FFF7975DB2569E7CD48E3E2B938C02)
2. 输入ps -ef | grep bundleName，查询应用使用率的进程号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/CrHDlMVISoCCr2TGTOXw8A/zh-cn_image_0000002835942591.png?HW-CC-KV=V1&HW-CC-Date=20261216T091524Z&HW-CC-Expire=31536000000&HW-CC-Sign=782CE28F83B5CCBA40F9E30C0142C7ACE8C49CC74CB7FFD8A0E29751C4391322)
3. 输入：top -p xxx，查看对应进程的使用率。查询结果中，CPU列显示进程的实时使用率。其中，xxx是进程ID(PID)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/nisdMrT5QCuUcSNKI8tYkg/zh-cn_image_0000002807502598.png?HW-CC-KV=V1&HW-CC-Date=20261216T091524Z&HW-CC-Expire=31536000000&HW-CC-Sign=4249AA50786B891BAA95CAF5B55F2160B2E7CCE21BC74CB4A076B05347B1C40B)
